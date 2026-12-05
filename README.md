# Compilador de Casos de Uso

## Informações acadêmicas

- **Instituição:** Universidade de Pernambuco – Escola Politécnica de Pernambuco (POLI/UPE)
- **Curso:** Engenharia da Computação
- **Disciplina:** Compiladores
- **Professor:** Luis Carlos de Sousa Menezes

## Equipe

- Lays Leticia Alves de Souza
- Ryan Gabriel Albuquerque Cavalcanti
- Luis Miguel Berzin de Lima
- Isabella [nome completo]

## Motivação

A elaboração manual de diagramas de casos de uso pode ser uma tarefa repetitiva e trabalhosa durante a documentação e a modelagem de sistemas de software.

O projeto propõe uma linguagem de domínio específico (DSL) que automatiza esse processo, permitindo que o usuário descreva atores, casos de uso e seus relacionamentos de maneira textual, com geração automática dos diagramas correspondentes.

## Descrição da linguagem

A linguagem permite declarar atores e casos de uso globalmente, definir múltiplos diagramas independentes e estabelecer relações de associação, inclusão, extensão e herança.

O compilador transforma o código de entrada em representações PlantUML e imagens no formato SVG, apresentadas por meio de uma interface web interativa.

## Estrutura do compilador

O projeto foi desenvolvido utilizando Python e a biblioteca Lark, seguindo as técnicas estudadas na disciplina.

| Etapa | Responsável |
|---|---|
| Análise léxica e sintática | Ryan |
| Tabela de símbolos e modelo intermediário | Isabella |
| Verificação semântica | Miguel |
| API Flask e interface web | Lays |
| Geração de código, renderização e integração | Equipe |

O processamento é realizado por meio de árvores sintáticas, utilizando recursão e estruturas `match/case`.

## Exemplo de programa

```text
{
    ATORES "Cliente", "Vendedor", "Gerente";
    CASOS "Realizar pagamento", "Consultar produtos", "Aplicar cupom";

    DIAGRAMA "Compras" {
        "Cliente" --> "Realizar pagamento"
        "Vendedor" --- "Consultar produtos"
        "Realizar pagamento" inclui "Aplicar cupom"
        "Gerente" herda "Vendedor"
    }

    DIAGRAMA "Atendimento" {
        "Cliente" --> "Consultar produtos"
    }
}
```

O exemplo gera dois diagramas independentes, compartilhando as declarações globais de atores e casos de uso.

## Funcionalidades

- Análise léxica e sintática formal com Lark.
- Geração de árvores sintáticas.
- Construção da tabela de símbolos.
- Verificação semântica com erros e avisos.
- Suporte a múltiplos diagramas.
- Geração automática de código PlantUML.
- Renderização de imagens SVG.
- Interface web com editor e numeração de linhas.
- Identificação da localização dos erros.
- Seleção de diagramas, cópia do PlantUML e download do SVG.

## Tecnologias utilizadas

- Python
- Lark
- Flask
- PlantUML
- Java
- Graphviz
- HTML, CSS e JavaScript
- Google Colab

## Como executar

A execução pelo Google Colab é recomendada.

1. Acesse o notebook pelo link abaixo.
2. Selecione **Ambiente de execução → Executar tudo**.
3. Aguarde a instalação das dependências e a execução das células.
4. Na última seção, será apresentada a interface web.
5. Clique em **Exemplo válido** e depois em **Compilar**.
6. Utilize o seletor para visualizar os diagramas gerados.

[Abrir notebook no Google Colab](https://colab.research.google.com/github/isabella-sn/compilador-casos-de-uso/blob/main/compilador-casos-de-uso/Compilador_Casos_de_Uso.ipynb)

## Testes e validação

O projeto inclui testes de análise semântica, geração de PlantUML, renderização SVG e compilação de múltiplos diagramas.

A interface também disponibiliza exemplos válidos e inválidos para demonstrar o funcionamento do compilador.

## Documentação complementar

A documentação técnica detalhada está disponível na [pasta do projeto](./compilador-casos-de-uso/).

Projeto desenvolvido para a segunda avaliação da disciplina de Compiladores da Universidade de Pernambuco.
