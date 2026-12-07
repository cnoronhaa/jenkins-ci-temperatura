# Jenkins com Docker Compose

O pipeline compila um conversor Java de temperaturas em um contêiner Maven. Um segundo contêiner usa as classes compiladas para executar quatro testes JUnit, dois para cada direção da conversão.

| Arquivo | Responsabilidade |
| --- | --- |
| [`compose.build.yml`](compose.build.yml) | Monta os fontes de produção e grava os arquivos `.class` em `target/classes`. |
| [`compose.test.yml`](compose.test.yml) | Monta as classes em modo somente leitura, compila os fontes de teste e publica os XMLs do Surefire no workspace. |
| [`Jenkinsfile.docker`](Jenkinsfile.docker) | Encadeia o checkout, a compilação e os testes. O Jenkins recebe o código de saída de cada contêiner e publica os resultados JUnit. |

| Cenário | Branch | Resultado esperado |
| --- | --- | --- |
| Compilação e testes | [`docker/sucesso`](https://github.com/cnoronhaa/jenkins-ci-temperatura/tree/docker/sucesso) | `SUCCESS` com quatro testes aprovados. |
| Erro de sintaxe no conversor | [`docker/falha-compilacao`](https://github.com/cnoronhaa/jenkins-ci-temperatura/tree/docker/falha-compilacao) | `FAILURE` durante a compilação. A etapa de testes fica pulada. |
