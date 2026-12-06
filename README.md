# DevOps : TP 2 et Chapitre 3

Travaux pratiques DevOps (ESPRIT) réalisés sur une VM Ubuntu 22.04 (Vagrant et VirtualBox).

## TP 2 : Intégration continue (Jenkins)

- Installation de Java 21, Git et Maven 3.9.9 (installé dans `/opt`, car la version 3.6.3 d'apt est refusée par le projet)
- Installation de Jenkins et des plugins : Git, Maven Integration, Sonargraph Integration, SonarQube Scanner
- Configuration des outils : JDK (`JAVA_HOME`) et Maven (`M2_HOME`)
- Job Pipeline `FirstPipeline` : stage `GIT` (fork de `jenkins-docs/simple-java-maven-app`, branche `master`), puis stage `MAVEN Build`
- Résultat : `BUILD SUCCESS`

Le script du pipeline est dans `tp2-jenkins/Jenkinsfile`.

## Chapitre 3 : Livraison continue (Docker)

- Installation de Docker et test avec `hello-world`
- Image personnalisée basée sur `alpine` avec Java 21 : `tp3-docker/Dockerfile`
- Commandes de base : `pull`, `run`, `ps`, `exec`, `rmi`, `stop`, `rm`
- Image publiée sur Docker Hub :

```bash
docker pull azizz2002/alpine:1.0.0
```
