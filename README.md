Voici l'architecture back-end détaillée pour exécuter ces deux processus métiers de bout en bout sur Supabase, de l'initiation par le client jusqu'à la livraison finale.

---

## 1. Processus Proxy Tasks (Service Abonnement)

Ce flux garantit que tu as accès à toutes les plateformes/stores cibles, que le paiement MoMo est exact (avec gestion des compléments), et que la carte bancaire est proprement retirée à la fin.

```
[CLIENT]                    [BACK-END SUPABASE]                  [DASHBOARD ADMIN]
   |                                 |                                   |
   |-- 1. POST (Détails & accès) --->|                                   |
   |    `status: INITIATED`          |-- 2. Notification Realtime ------>|
   |                                 |                                   | (Admin teste les accès)
   |                                 |<-- 3. Update `status: ACCEPTED` --|
   |<-- 4. Notification Realtime ----|      (ou REJECTED)                |
   |                                 |                                   |
   |-- 5. POST (MoMo + Capture) ---->|                                   |
   |    `status: PAYMENT_SUBMITTED`  |-- 6. Notification Realtime ------>|
   |                                 |                                   | (Admin vérifie le montant)
   |                                 |<-- 7a. Si incomplet: -------------|
   |                                 |    `INCOMPLETE_PAYMENT`           |
   |<-- 7b. Lien de complément ------|                                   |
   |    (Boucle sur sous-lien MoMo)  |                                   |
   |                                 |<-- 8. Si exact: `PAID` -----------|
   |                                 |    `status: PROCESSING`           |
   |                                 |                                   | (Abonnement effectué +
   |                                 |                                   |  carte bancaire retirée)
   |                                 |<-- 9. Update `COMPLETED` ---------|
   |<-- 10. Notification succès -----|    `card_unbound_confirmed: TRUE` |

```

### Point technique & étapes du workflow Proxy :

1. **Initiation Client (`INITIATED`) :**
* Le client remplit le formulaire (Plateforme, OAuth/Direct, Store cible, Email/Mdp, Contact/WhatsApp).
* Un trigger Supabase positionne automatiquement `expected_amount_xof` via une fonction de calcul (Montant abonnement + commission PayBridge).
* **RLS :** L'utilisateur (connecté ou anonyme via jeton de session anonyme) a le droit de lire et modifier *uniquement* sa propre tâche.


2. **Vérification des Accès par l'Admin (`ACCEPTED` ou `REJECTED`) :**
* L'admin reçoit un événement en temps réel (`supabase.channel('proxy_tasks')`).
* Tu tentes une pré-connexion sur la plateforme ou le store.
* Si les accès fonctionnent : Mise à jour en `ACCEPTED`. Le client reçoit l'ordre de payer.
* Si les accès échouent : Rejet ou demande de correction via `LOCAL_CHAT`/WhatsApp.


3. **Soumission du Paiement MoMo (`PAYMENT_SUBMITTED`) :**
* Le client téléverse sa capture d'écran de transfert MoMo dans le Bucket Storage Supabase `momo-proofs` (dossier `/proxy`).
* Il fournit son numéro émetteur. Le statut passe à `PAYMENT_SUBMITTED`.


4. **Contrôle du Montant & Complément (`INCOMPLETE_PAYMENT` vs `PAID`) :**
* **Cas A (Montant correct) :** Statut passe à `PAID`, puis immédiatement à `PROCESSING`.
* **Cas B (Manque d'argent) :** Statut passe à `INCOMPLETE_PAYMENT`. Une RPC génère un sous-lien unique de complément. Le client réémet une capture via `completion_proof_image_url` et `completion_amount_xof` jusqu'à validation.
* **Cas C (Dispute / Demande de remboursement) :** Passsage en `DISPUTE`. Après remboursement manuel hors-plateforme, l'admin passe la tâche en `REFUNDED`.


5. **Exécution & Clôture Sécurisée (`PROCESSING` $\to$ `COMPLETED`) :**
* L'admin applique la carte virtuelle PayBridge sur le compte cible/store.
* L'abonnement est activé.
* **Obligation de sécurité :** L'admin désactive et retire la carte du compte client, se déconnecte, puis coche `card_unbound_confirmed = TRUE` dans le dashboard.
* La fonction RPC de clôture passe la tâche à `COMPLETED` et purge les mots de passe sensibles stockés si configuré.



---

## 2. Processus Token Orders (Achat de Jetons Calculatrice)

Ce flux est plus court et optimisé pour être traité rapidement, préfigurant l'automatisation par lecture IA des SMS MoMo.

```
[CLIENT]                    [BACK-END SUPABASE]                  [ADMIN / ENGINE IA]
   |                                 |                                    |
   |-- 1. POST (Paiement MoMo) ----->|                                    |
   |    `status: PENDING`            |-- 2. Trigger Supabase Realtime --->|
   |    (Téléversement Capture)      |                                    | (Rapprochement SMS MoMo
   |                                 |                                    |  ou validation Dashboard)
   |                                 |<-- 3. Validation via RPC ----------|
   |                                 |    `approve_token_order(order_id)` |
   |                                 |-- 4. Incrémentation du solde ----->|
   |<-- 5. Jetons crédités ----------|    (Table profils/tokens)          |

```

### Point technique & étapes du workflow Token :

1. **Initiation Client (`PENDING`) :**
* Le client choisit son pack de jetons.
* Il effectue le transfert MoMo, téléverse sa capture d'écran sur le Bucket Storage `momo-proofs` (dossier `/tokens`), et entre son numéro payeur.
* L'enregistrement s'effectue dans `token_orders` avec le statut `PENDING`.


2. **Rapprochement & Validation (`APPROVED` / `REJECTED`) :**
* Le dashboard Admin (ou le futur module d'analyse SMS) compare :
* Le numéro payeur (`paid_phone_number`).
* Le montant exact (`amount_xof`).
* La référence de transaction MoMo (`transaction_ref`).


* En cas de non-conformité : Statut `REJECTED`.


3. **Attribution Atomique des Jetons (Fonction SQL RPC) :**
* Pour éviter tout problème d'accès simultané (race condition), la validation ne se fait pas par un simple `UPDATE`, mais via une fonction PL/pgSQL transactionnelle stricte :



```sql
CREATE OR REPLACE FUNCTION public.approve_token_order(p_order_id UUID)
RETURNS VOID AS $$
DECLARE
    v_order public.token_orders%ROWTYPE;
BEGIN
    -- 1. Verrouiller la ligne pour éviter les doubles validations
    SELECT * INTO v_order 
    FROM public.token_orders 
    WHERE id = p_order_id AND status = 'PENDING' 
    FOR UPDATE;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Commande introuvable ou déjà traitée.';
    END IF;

    -- 2. Valider la commande
    UPDATE public.token_orders 
    SET status = 'APPROVED', updated_at = now() 
    WHERE id = p_order_id;

    -- 3. Créditer le solde de jetons (si l'utilisateur est enregistré)
    IF v_order.user_id IS NOT NULL THEN
        UPDATE public.user_profiles
        SET token_balance = token_balance + v_order.tokens_requested
        WHERE user_id = v_order.user_id;
    END IF;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

```

---

## 3. Synthèse de l'Infrastructure Back-End Requise

Pour supporter techniquement ces deux flux sans perte de données :

1. **Supabase Realtime :** Activé sur `proxy_tasks` et `token_orders` pour mettre à jour instantanément les interfaces client et dashboard sans rafraîchissement manuel de la page.
2. **Storage Buckets :**
* Bucket privé `momo-proofs` avec politiques d'accès restreintes (lecture réservée à l'admin et au propriétaire du fichier).


3. **Database Triggers :**
* `update_updated_at_column()` sur les deux tables pour suivre précisément les dates de modification à chaque changement de statut.



Les bases de données pour ces deux flux métiers sont ainsi sécurisées et formalisées.
