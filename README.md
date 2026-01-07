# Pipeline CI com Trivy

Este repositório demonstra como eu fiz a implementação de uma Pipeline de CI (Integração Contínua) focada em DevSecOps no meu site [paulofabiano.com.br](https://paulofabiano.com.br). 

O objetivo principal é garantir que nenhuma imagem Docker seja buildada ou enviada para um registry se contiver vulnerabilidades críticas ou configurações inseguras, sem a devida aprovação dos stakeholders, que no meu caso sou eu mesmo haha.

## Sumário

* [Estrutura do Projeto](#estrutura-do-projeto)
* [Requisitos e Dependências](#requisitos-e-dependências)
* [Execução da Pipeline de CI](#execução-da-pipeline-de-ci)
* [MailGun](#mailgun)
* [Build e Push](#build-e-push)
* [Lista de Tarefas](#lista-de-tarefas)

## Estrutura do Projeto

Segue a estrutura do repositório.

```text
.
├── .github/
│   └── images/           
├── jenkins/
│   └── Jenkinsfile-ci    # Pipeline CI
├── trivy/
│   └── templates/
│       └── html.tpl      # Template customizado para geração de relatórios HTML
└── README.md             # Documentação principal do projeto
```

## Requisitos e Dependências

Para a execução desse projeto é necessário que tenhamos as seguintes tecnologias instaladas e configuradas no ambiente.

- Jenkins: Orquestração da pipeline.

- Docker: Conteinerização da aplicação.

- Trivy: Scanner de segurança para vulnerabilidades e configurações.

- MailGun: Serviço de entrega de e-mails para alertas de segurança.

## Execução da Pipeline de CI

A pipeline utiliza a ferramenta [Trivy](https://trivy.dev/docs/latest/getting-started/) para fazer o scan no projeto. Com o Trivy nós escaneamos o projeto em busca de problemas relacionados a

- Misconfigs
- Vulnerabilidades em Dependências
- Secrets

Na pipeline utilizamos o seguinte comando

```bash
 trivy fs \
    --scanners vuln,secret,config \
    --severity HIGH,CRITICAL \
    --ignore-unfixed \
    --format template \
    --template "@trivy/templates/html.tpl" \
    --output report.html \
    .
```

Cada flag executa uma ação que irei detalhar logo abaixo.

- trivs fs: Diz ao `Trivy` para escanear o sistema de arquivos local(o diretório do projeto).
- --scanners vuln,secret,config: Habilita o scan de
    - vuln: CVEs em bibliotecas do código(pom.xml, package-lock.json)
    - secret: Busca por senhas, tokens de API ou chaves privadas que possam existir código.
    - config: Verifica erros de configuração (Misconfigs) no Dockerfile ou arquivos Kubernetes.
- --severity HIGH,CRITICAL: O Trivy vai informar apenas sobre severidades altas ou críticas.
- --ignore-unfixed: Ignora vulnerabilidades que ainda não têm correção disponível pelos mantenedores.
- --format template --template "@trivy/templates/html.tpl": Aqui nós estamos utilizando um template customizado para fazer um relatório e enviá-lo via email atráves do MailGun.
    - Exemplo
    ![Report](.github/images/report-trivy.png)
> Nota: Podemos criar templates customizados. Cheque a documentação: [Trivy Reports](https://trivy.dev/docs/latest/configuration/reporting/).

> Nota: No repositório já existe um template customizado, fique a vontade para criar o seu ou customizar o que já existe.
- .(Ponto final): Indica que o escaneamento deve começar no diretório atual (a raiz do repositório).

## MailGun

O MailGun fica responsável por enviar o email aos StakeHolders que vão avaliar os problemas que foram encontrados relacionados no projeto.

A depender do problema que exista o responsável pelo projeto pode escolher se deseja prosseguir com a execução da pipeline ou não.

![Vamos seguir?](.github/images/seguir.png)

Caso decida que os problemas podem ser ignorados no momento, pode-se seguir com a pipeline. Os próximos passos da pipeline são o build e o push da imagem no DockerHub para que possamos seguir com a pipeline de CD.

## Build e Push

Se não existirem problemas, o Build e Push ocorrem normalmente. Caso o Trivy encontre algum problema podemos seguir ou não com a pipeline. O fluxo de decisão seria

- Abortar: Se uma vulnerabilidade "Zero Day" ou um segredo (API Key) exposto for encontrado, a pipeline é encerrada imediatamente, protegendo o ambiente de produção.
- Proseguir: Caso os problemas encontrados sejam conhecidos, de baixo risco para o ambiente específico ou ainda não possuam correção (unfixed), o responsável pode autorizar o prosseguimento. 

## Lista de Tarefas

Abaixo estão as próximas implementações planejadas para aumentar a maturidade da pipeline.

- Implementar um Dynamic Application Security Testing (DAST).
- Melhorar o HTML do report.
- Redução de Boilerplate com Jenkins Shared Libraries
> Nota: Isso permitirá que eu aplique o mesmo padrão de segurança em todas as minhas pipelines sem repetir código.