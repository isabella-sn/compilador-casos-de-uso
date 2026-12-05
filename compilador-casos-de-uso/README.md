# Compilador de Casos de Uso

Trabalho da disciplina de **Compiladores**, POLI/UPE, orientado pelo professor Luis Carlos de Sousa Menezes.

A linguagem de domínio específico automatiza a criação e a manutenção de diagramas UML de casos de uso. Um programa pode compartilhar declarações de atores e casos de uso entre vários diagramas. Cada bloco gera seu próprio PlantUML e SVG.

## Executar no Google Colab

1. Faça upload de [Compilador_Casos_de_Uso_FINAL.ipynb](Compilador_Casos_de_Uso_FINAL.ipynb) em **Arquivo > Fazer upload de notebook**.
2. Selecione **Ambiente de execução > Executar tudo**. A primeira célula instala as dependências do Colab e baixa o PlantUML.
3. Confira a árvore sintática, os resultados dos testes e os dois SVGs exibidos no notebook.
4. Na última célula, clique em **Compilar**. Use o seletor para alternar entre diagramas, ou clique em um diagnóstico para selecionar a linha do código. A interface permite copiar o PlantUML e baixar o SVG do diagrama selecionado.

## Equipe

| Fase | Responsável original | Responsabilidade |
|---|---|---|
| Análise léxica e sintática | Ryan | Gramática e árvore sintática |
| Tabela e modelo intermediário | Isabella | Símbolos globais e relações por diagrama |
| Verificação semântica | Miguel | Erros S01–S06 e avisos W01–W03 |
| PlantUML e renderização | Equipe | Um desenho por diagrama |
| API e interface | Lays / equipe | Integração, seleção e visualização dos diagramas |

## Linguagem

As declarações `ATORES` e `CASOS` valem para todo o programa, inclusive quando aparecem depois de um bloco `DIAGRAMA`. As relações, a detecção de repetição e os ciclos de inclusão são avaliados dentro de cada diagrama. Casos citados nas relações podem ser inferidos.

### Estruturas da linguagem

| Estrutura | Descrição |
|---|---|
| `ATORES` | Declara os atores do sistema. |
| `CASOS` | Declara os casos de uso. |
| `DIAGRAMA` | Define um diagrama independente. |
| `-->` | Representa uma associação. |
| `---` | Representa uma associação. |
| `inclui` | Representa uma relação de inclusão (include). |
| `extende` | Representa uma relação de extensão (extend). |
| `herda` | Representa uma relação de generalização entre atores. |
| `#` | Indica um comentário até o final da linha. |
| `{ }` | Delimita os blocos do programa e dos diagramas. |
| `;` | Finaliza uma declaração global. |

As palavras-chave diferenciam maiúsculas de minúsculas. Os nomes ficam entre aspas duplas e podem conter espaços e acentos. A declaração de casos é opcional quando eles podem ser inferidos pelas relações.

## 5. Exemplos de programas

### Exemplo 1 — Múltiplos diagramas

```text
{
    ATORES "Cliente", "Vendedor", "Gerente";
    CASOS "Realizar pagamento", "Consultar produtos";

    DIAGRAMA "Compras" {
        "Cliente" --> "Realizar pagamento"
        "Vendedor" --- "Consultar produtos"
        "Gerente" herda "Vendedor"
    }

    DIAGRAMA "Atendimento" {
        "Cliente" --> "Consultar produtos"
    }
}
```

Nesse exemplo, são gerados dois diagramas independentes: Compras e Atendimento.

`ATORES` e `CASOS` são declarações globais compartilhadas. Cada `DIAGRAMA` possui suas próprias relações.

### Exemplo 2 — Inclusão e extensão

```text
{
    ATORES "Cliente";
    CASOS "Comprar", "Pagar", "Aplicar cupom";

    DIAGRAMA "Loja" {
        "Cliente" --> "Comprar"
        "Comprar" inclui "Pagar"
        "Aplicar cupom" extende "Comprar"
    }
}
```

Nesse exemplo, o caso de uso Comprar inclui obrigatoriamente o caso Pagar, enquanto Aplicar cupom representa uma extensão de Comprar.

### Exemplo 3 — Programa com erro semântico

```text
{
    ATORES "Cliente";
    CASOS "Comprar";

    DIAGRAMA "Loja" {
        "Funcionario" --> "Comprar"
    }
}
```

O compilador deve identificar um erro semântico, pois o ator Funcionario não foi declarado.

## Fases do compilador

1. O Lark reconhece os tokens e aplica a gramática LALR para gerar uma árvore sintática.
2. Duas passagens recursivas registram declarações e relações, depois inferem os casos de uso implícitos.
3. A verificação semântica valida declarações, tipos e relações. Erros interrompem a compilação. Avisos permitem gerar os diagramas.
4. O gerador traduz cada diagrama para PlantUML. O PlantUML e o Graphviz renderizam o SVG.

| Código | Diagnóstico |
|---|---|
| L01 | Caractere inválido |
| E01 | Programa fora da gramática |
| S01 | Nome declarado mais de uma vez com o mesmo tipo |
| S02 | Nome declarado como ator e como caso de uso |
| S03 | Falta um ator declarado em uma associação ou herança |
| S04 | Tipo de símbolo incompatível com a relação |
| S05 | Caso inclui ou estende a si próprio, ou ator herda de si próprio |
| S06 | Ciclo de inclusão no diagrama |
| W01 | Relação repetida no diagrama |
| W02 | Ator declarado sem participação em relações |
| W03 | Caso de uso declarado sem participação em relações |
| G01 | Falha na renderização SVG |

## Executar localmente

Instale Python 3.10+, Java e Graphviz, com `java` e `dot` no PATH. Salve o [JAR do PlantUML usado no Colab](https://repo.maven.apache.org/maven2/net/sourceforge/plantuml/plantuml/1.2025.4/plantuml-1.2025.4.jar) como `plantuml.jar` no diretório de execução do notebook. Também é possível apontar para o JAR pela variável de ambiente `PLANTUML_JAR`.

```bash
python -m pip install -r requirements.txt notebook
python -m notebook Compilador_Casos_de_Uso_FINAL.ipynb
```

Execute as células em ordem. A última abre o servidor em `http://localhost:5000`.

## API Flask

- `GET /` serve o editor.
- `POST /compilar` recebe `{"codigo": "..."}`. A resposta inclui `ok`, `diagramas`, `erros` e `avisos`. Cada diagrama tem `nome`, `plantuml` e `svg`. Os campos `plantuml` e `svg` no nível superior correspondem ao primeiro diagrama, quando houver.
- Diagnósticos têm `codigo`, `fase`, `severidade`, `linha`, `coluna` e `mensagem`. Uma requisição bem formada retorna HTTP 200, inclusive se a compilação emitir diagnósticos. Um corpo inválido retorna HTTP 400.
