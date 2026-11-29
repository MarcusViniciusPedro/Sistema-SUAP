# Sistema-SUAP — Gestão de Chamados Acadêmicos

Projeto final da disciplina: evolução do Sistema de Gestão de Chamados Acadêmicos em uma aplicação **Spring Boot** funcional, organizada em camadas (Controller / Service / Repository / Model / DTO), com persistência de dados, interface web (Thymeleaf), API REST e recursos de relatório e exportação.

O código-fonte do projeto Spring Boot fica em `Sistema_Gestao_Chamados_Academicos_Java21/` (onde está o `pom.xml`).

## Tecnologias

- Spring Boot 3.3.5 (Java 21, Maven)
- Spring MVC + Thymeleaf (telas web)
- Spring Data JPA + banco em memória H2
- Apache PDFBox 2.0.30 e Apache POI 5.2.5 (exportação de PDF e Excel)
- Pacote base: `br.edu.ifsp.lgp2`

## Funcionalidades

- Cadastro, listagem, edição, mudança de status e exclusão de chamados pela interface web.
- Listagem com filtros dinâmicos (busca por título/descrição, status, categoria, prioridade e período de abertura).
- Página de **indicadores** com três gráficos de pizza.
- Tela de **pré-visualização do relatório** com download em CSV, Excel e PDF.
- **API REST** completa para operações sobre chamados.
- Visual repaginado em CSS no estilo SUAP (barra superior charcoal e acentos verdes IFSP).

## Como executar

> **Atenção — exige JDK 21 (não Java 25).** O projeto usa **Spring Boot 3.3.5**, que **não suporta bytecode do Java 25**. Se a aplicação for iniciada com o JDK 25, ela falha com o erro `Unsupported class file major version 69`. Use o **Temurin/Adoptium JDK 21** (por exemplo, `C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot`). Não é necessário ter o Maven instalado globalmente: o projeto inclui o **Maven Wrapper** (`mvnw`, `mvnw.cmd`, `.mvn/wrapper/`).

A partir da pasta do projeto (`Sistema_Gestao_Chamados_Academicos_Java21/`):

**Windows (PowerShell):** aponte o `JAVA_HOME` para o JDK 21 **antes** de rodar o wrapper:

```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-21.0.13.10002-hotspot"
.\mvnw clean spring-boot:run
```

**Linux/macOS:**

```bash
./mvnw clean spring-boot:run
```

Para compilar e rodar os testes:

```bash
./mvnw clean test
```

> **Dica ao trocar de JDK:** se você já tinha compilado o projeto com outra versão do Java, apague a pasta `target/` antes de recompilar para evitar `.class` desatualizados (stale) de uma execução anterior.

A aplicação sobe em `http://localhost:8080`. O acesso às telas exige autenticação (tela de login em `/login`).

### Console do H2

O banco é em memória (H2). O console web fica disponível em `http://localhost:8080/h2-console`, usando a URL JDBC, o usuário e a senha definidos em `src/main/resources/application.properties`. Como os dados ficam em memória, eles são reiniciados a cada execução da aplicação.

## Página de indicadores e os três gráficos de pizza

A rota `GET /indicadores` monta o painel de métricas (total, abertos, em análise, concluídos, cancelados, prioridade alta/urgente e percentual concluído) e exibe **três gráficos de pizza**. Todos os valores vêm do servidor, calculados em `ConsultaService` e transportados pelo record `IndicadoresDTO`:

1. **Totais por status** — distribui os chamados entre ABERTO, EM_ANALISE, CONCLUIDO e CANCELADO.
2. **Totais por categoria** — agrupa dinamicamente os chamados pela categoria (texto livre); itens sem categoria entram como "Sem categoria". As fatias são ordenadas da maior para a menor contagem.
3. **Totais por prioridade** — usa o conjunto fixo BAIXA, MEDIA, ALTA e URGENTE, sempre nessa ordem.

Os gráficos são renderizados **sem dependências externas (sem CDN)**: cada pizza é desenhada em um elemento `<canvas>` por JavaScript puro, a partir dos dados injetados pelo Thymeleaf (atributos `data-*` para o gráfico de status e listas ocultas para categoria e prioridade). Ao lado de cada gráfico há uma legenda com rótulo, valor absoluto e percentual de cada fatia. A paleta verde é a mesma usada no restante do sistema.

## Tela de pré-visualização do relatório

A rota `GET /relatorios/preview` mostra como ficará o relatório **antes do download**. A tela reúne:

- um formulário de filtros (busca, status, categoria, prioridade e período) com os mesmos critérios usados na listagem;
- os **totais do recorte filtrado** (equivalentes ao painel de indicadores aplicado ao filtro);
- uma **folha em estilo de documento** que reproduz exatamente o conteúdo do arquivo que será baixado — mesmo título, mesmas colunas e mesma ordem (ID, Título, Categoria, Status, Prioridade, Responsável, Abertura), usando os mesmos dados.

Na própria tela há os botões de download em **CSV**, **Excel** e **PDF**. Eles apontam para `GET /relatorios/exportar/{formato}` (`csv`, `excel` ou `pdf`) e repassam os filtros aplicados, de modo que o arquivo baixado corresponde exatamente ao que foi pré-visualizado. A rota antiga `GET /relatorios` redireciona para `/relatorios/preview` preservando os filtros na query string.

### Como testar o relatório e a exportação

1. Acesse `/relatorios/preview` e ajuste os filtros desejados.
2. Confira a folha de pré-visualização e os totais do recorte.
3. Clique em **Baixar CSV**, **Baixar Excel** ou **Baixar PDF**; o arquivo gerado (`chamados.csv`, `chamados.xlsx` ou `chamados.pdf`) reflete o mesmo recorte.

## Visual (CSS)

A folha única `src/main/resources/static/css/style.css` foi repaginada para se aproximar do visual do SUAP, mantendo a paleta verde IFSP. Principais pontos:

- barra superior (`<header>`) em charcoal, horizontal, com título e navegação em tons claros e borda verde de destaque;
- botões como pílulas verdes sólidas, com hover que escurece e eleva levemente;
- cartões brancos arredondados, com borda suave e sombra leve;
- tabelas com cabeçalho verde suave, separadores de linha discretos, faixa zebrada e destaque ao passar o mouse;
- campos de formulário arredondados com anel de foco verde;
- layout responsivo (ajustes para telas até 720px).

Não há framework de CSS, CDN, fonte externa nem imagem: é uma única folha autossuficiente (pilha de fontes do sistema), que apenas reestiliza o HTML existente sem alterar o markup.

## API REST

Base: `/api/chamados` (respostas em JSON, reaproveitando a mesma camada Service das telas).

| Método | Rota | Descrição |
| ------ | ---- | --------- |
| GET | `/api/chamados` | Lista os chamados; aceita os mesmos filtros opcionais da listagem (busca, status, categoria, prioridade, período). |
| GET | `/api/chamados/{id}` | Busca um chamado por id (404 se não existir). |
| POST | `/api/chamados` | Cria um chamado a partir do `ChamadoCadastroDTO` (título, descrição e categoria); retorna 201. |
| PUT | `/api/chamados/{id}` | Atualização completa do chamado; exige todos os campos obrigatórios e status/prioridade válidos (400 para corpo incompleto ou inválido, 404 se o id não existir). |
| DELETE | `/api/chamados/{id}` | Exclui o chamado (204 em caso de sucesso, 404 se não existir). |

Rotas auxiliares da API: `GET /api/chamados/indicadores` (mesmos indicadores da tela) e `PUT /api/chamados/{id}/status` (atualização apenas do status).

### Exemplos de entrada/saída da API REST

Os arquivos `entrada.json` e `saida.json`, em `Sistema_Gestao_Chamados_Academicos_Java21/docs/api/`, documentam o contrato da operação de criação de chamado:

- `entrada.json`: corpo da requisição `POST /api/chamados`, com os campos do `ChamadoCadastroDTO` (título, descrição e categoria).
- `saida.json`: resposta JSON do chamado criado, com os campos preenchidos pela `ChamadoFactory` (status ABERTO, prioridade e responsável conforme a categoria, datas de abertura e atualização).

Como o formato JSON não aceita comentários, a explicação dos arquivos fica registrada aqui.
