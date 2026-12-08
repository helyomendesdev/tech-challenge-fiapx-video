# tech-challenge-fiapx-video — FIAP X (Fase 5)

FIAP X — processamento de videos (Tech Challenge Fase 5, FIAP Postech SOAT).
SQUELETON publicado pelo CI/CD (Hélio). Dono: **SEM DONO (a definir no grupo)**.

[![CI](https://github.com/helyomendesdev/tech-challenge-fiapx-video/actions/workflows/ci.yml/badge.svg)](https://github.com/helyomendesdev/tech-challenge-fiapx-video/actions/workflows/ci.yml)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=helyomendesdev_tech-challenge-fiapx-video)](https://sonarcloud.io/summary/new_code?id=helyomendesdev_tech-challenge-fiapx-video)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=helyomendesdev_tech-challenge-fiapx-video&metric=coverage)](https://sonarcloud.io/summary/new_code?id=helyomendesdev_tech-challenge-fiapx-video)

Status: **SKELETON** — estrutura + CI/CD no molde da Fase 4. O codigo real
entra via PR do dono (main protegida: squash, 1 review, strict, enforce_admins).

## Estrutura

`video_service/` (codigo do servico - a entrar), `tests/`, `.github/workflows/` (CI/CD molde F4), `Dockerfile` (placeholder), `sonar-project.properties`

## Padrao do repo (Fase 4)

- `main` protegida; branch de trabalho -> PR squash -> merge
- CI: testes com cobertura >= 80% (--cov-fail-under), SonarCloud (se SONAR_TOKEN), build Docker --platform linux/amd64
- CD: preflight de credenciais AWS, jobs OIDC no nivel do job (S8233), environments homologacao/producao
- SonarCloud: autoscan OFF; projetos sob `helyomendesdev` (org)

## Proximos passos

- video: codigo do servico (dono acima)
- SonarCloud: criar projeto + SONAR_TOKEN no secret do repo (autoscan off)
- OIDC/IRSA: Terraform no `tech-challenge-fiapx-infra`
