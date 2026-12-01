# terraform-aws-ec2-server : pile web NovaSphere

Module de l'équipe : la « pile web » commune à dev et prod du projet NovaSphere (dépôt `FrampoD/project-terraform`). Les deux environnements l'appellent au même tag.

Il crée : Security Groups (ALB public en HTTP, instances joignables depuis l'ALB seulement), Launch Template (IMDSv2, profil IAM, amorçage par `bootstrap.sh`), ALB, target group, listener HTTP et Auto Scaling Group (minimum 2, health check ELB).

## Utilisation

```hcl
module "web" {
  source = "git::https://github.com/FrampoD/terraform-aws-ec2-server.git?ref=v2.0.0"

  environment = var.environment
  vpc_id      = module.vpc.vpc_id
  subnet_ids  = module.vpc.public_subnets
  ami_id      = data.aws_ami.debian.id
}
```

Le module ne contient pas de bloc `provider` : c'est l'appelant qui le configure.

## Entrées principales

| Variable | Rôle | Défaut |
|---|---|---|
| `environment` | `dev` ou `prod` (validé) | — |
| `vpc_id`, `subnet_ids` | réseau (au moins 2 subnets, validé) | — |
| `ami_id` | AMI Debian 12 | — |
| `instance_type` | type d'instance | `t3.micro` |
| `instance_profile_name` | profil IAM | `LabInstanceProfile` |
| `min_size` / `max_size` / `desired_capacity` | taille de l'ASG (`min_size >= 2`, validé) | 2 / 4 / 2 |

## Sorties

`alb_dns_name`, `target_group_arn`, `asg_name`, `web_security_group_id`.

## Mise à jour des instances

Une modification du Launch Template (AMI, type d'instance, `bootstrap.sh`) crée une nouvelle version, et le nom de l'ASG en dépend (`<projet>-<env>-web-v<version>`). Terraform crée alors un nouvel ASG, attend que `min_size` instances soient saines derrière l'ALB, puis supprime l'ancien (`create_before_destroy`). Le service reste disponible pendant l'opération.

Le Learner Lab refuse `autoscaling:StartInstanceRefresh` : un bloc `instance_refresh` ferait échouer l'apply.

## Le secret

Le script de démarrage lit `/<project>/<environment>/db_password` dans Parameter Store. Le paramètre est créé par l'environnement appelant, pas par le module. La page affiche « Secret charge : oui/non », jamais la valeur.

## Versions

Une version par évolution, publiée par un tag `vX.Y.Z` qu'on ne modifie jamais après publication.

## Historique des versions

| Tag | Contenu |
|---|---|
| `v1.0.0` | Module des TP : une instance EC2 avec son Security Group (SSH, ports publics) |
| `v2.0.0` | Pile web complète : ALB, target group, listener, Launch Template (IMDSv2), ASG, Security Groups sans SSH. Interface incompatible avec v1 |
| `v2.1.0` | Version du module affichée sur la page web ; ASG recréé à chaque nouvelle version du Launch Template (au lieu de `instance_refresh`, refusé par le lab) ; délai de retrait du target group à 30 s. Interface inchangée |
| `v2.1.1` | La page affiche « Version : v2.1.1 ». Interface inchangée |
