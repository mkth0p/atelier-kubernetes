# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :** Boudjedid Julien
**Groupe :** ING2 APP RS1

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > 3 nœuds. `k3d-lab-server-0` (ROLES `control-plane`) est le master : API Server, scheduler, état du cluster. `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les workers qui font tourner les pods (dans k3s le server accepte aussi des pods, il en a reçu à l'exercice 5).
   > Sur le cluster « vide », il y a déjà des pods dans le namespace `kube-system` : coredns, local-path-provisioner, metrics-server, traefik, un svclb-traefik par nœud et les jobs helm-install-traefik (Completed).
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > 4 conteneurs : `k3d-lab-server-0`, `k3d-lab-agent-0`, `k3d-lab-agent-1` (image `rancher/k3s:v1.35.5-k3s1`) et `k3d-lab-serverlb` (image `k3d-proxy`, le load balancer qui publie le port 8081). Un nœud k3d est un conteneur Docker qui fait tourner k3s, et les pods tournent à l'intérieur de ce conteneur.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > Le Deployment `web`, qui a créé le ReplicaSet `web-68d995574f`, qui a créé le pod `web-68d995574f-58xz8`. Le Service `web` vient de `kubectl expose`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > `web-68d995574f-58xz8` est passé en Terminating et un nouveau pod `web-68d995574f-6g7j4` est apparu tout de suite (Pending, ContainerCreating, Running en 5 s). Le nom a changé. Le ReplicaSet doit garder 1 pod : il en voit 0 et en recrée un (boucle de réconciliation).

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Après avoir relancé le tunnel, la page est revenue à « Welcome to nginx! ». Le nouveau pod repart de l'image nginx : le système de fichiers du conteneur est éphémère, la modification faite avec `kubectl exec` n'existait que dans l'ancien conteneur.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le port-forward vers `svc/web` s'attache à un seul pod au lancement. Ce pod supprimé, le tunnel casse : `curl` sort en erreur 52 et `/tmp/web.log` affiche `error: lost connection to pod`. Il faut relancer le port-forward pour qu'il prenne le nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `create` est impératif : il crée l'objet et échoue s'il existe déjà. `apply` est déclaratif : on décrit l'état voulu dans un fichier YAML, et Kubernetes crée l'objet ou le met à jour pour qu'il corresponde (`configmap/site-html configured`, `service/site unchanged`). On peut relancer `apply` autant de fois qu'on veut, et les fichiers restent dans Git.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Il désigne les pods qui reçoivent le trafic : les pods prêts qui ont le label `app: site` deviennent les endpoints du Service (`kubectl get endpoints site` → `10.42.2.7:80`). S'il ne correspond à aucun pod, le Service existe mais n'a aucun endpoint, et les requêtes n'arrivent nulle part.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   ```
   NAME                   READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-75775484b-drqwf   1/1     Running   0          6s    10.42.0.5   k3d-lab-server-0   <none>           <none>
   site-75775484b-jr7bq   1/1     Running   0          6s    10.42.1.7   k3d-lab-agent-0    <none>           <none>
   site-75775484b-w9tp2   1/1     Running   0          2m    10.42.2.7   k3d-lab-agent-1    <none>           <none>
   ```
   > Un réplica par nœud : server-0, agent-0 et agent-1.
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > `ImagePullBackOff` (après `ErrImagePull`). La cause est dans les Events de `kubectl describe pod site-fc576997-rn2xz` : `Failed to pull image "nginx:9.99": ... docker.io/library/nginx:9.99: not found`. Ce tag n'existe pas.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui, la page s'affichait toujours. Le rolling update ne retire un ancien pod que quand le nouveau est prêt. Le pod en 9.99 ne démarrait pas, donc les 3 pods en `nginx:1.28` sont restés Running et le Service gardait ses 3 endpoints. Après `kubectl rollout undo`, `kubectl diff -f k8s/site/` ne montre plus de différence.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://vigilant-winner-7p9xvvgx44x3xp7w-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > `kubectl get deploy mario` l'affiche comme `site` et `web`. Oui : les deux passent par l'API Server du control plane. Portainer tourne dans le cluster avec le ServiceAccount `portainer-sa-clusteradmin`. La seule différence est que Portainer ajoute ses labels (`io.portainer.kubernetes.application.stack: mario`, `io.portainer.kubernetes.application.owner: admin`, `io.portainer.kubernetes.application.stackid: "1"`).

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > A, B, C et D.
    > - A : Ingress `site` (Traefik) sur le port 8081. En supprimant 2 pods sur 3, le site reste accessible sans relancer de tunnel : 14 réponses 200 sur 15, et une seule 504 au moment de la suppression.
    > - B : readinessProbe HTTP sur `/`, requests 50m / 32Mi et limits 100m / 64Mi. Avec la probe sur `/nope` (testé dans `prod`), le nouveau pod reste `0/1 Running` (`Readiness probe failed: HTTP probe failed with statuscode: 404`). Il n'entre pas dans les endpoints et le rollout bloque, pendant que les anciens pods continuent de servir. Annulé avec `kubectl rollout undo`.
    > - C : `drain` de `k3d-lab-agent-0` : ses pods sont recréés sur server-0 et agent-1. Portainer reste Pending, car son volume local-path est sur agent-0. Après `uncordon`, les pods `site` ne reviennent pas sur agent-0 : Kubernetes ne rééquilibre pas, il place seulement les nouveaux pods. Portainer, lui, repart sur agent-0.
    > - D : namespace `prod` avec une deuxième copie du site (mêmes noms `site`, `site-html`) sans conflit avec `default`.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
