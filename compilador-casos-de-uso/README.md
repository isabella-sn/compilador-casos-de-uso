# Compilador de Casos de Uso

Trabalho da disciplina de **Compiladores**.

O compilador recebe uma descrição de sistema em **português controlado** (independente de tecnologia) e gera um **diagrama de casos de uso em PlantUML** (dependente de tecnologia), com renderização em SVG e uma interface web feita em Flask.

## Equipe

| Fase | Responsável | Seção do notebook |
| --- | --- | --- |
| Análise léxica e sintática | Ryan | 1 e 2 |
| Tabela de símbolos e modelo intermediário | Isa | 3 |
| Verificação semântica | Miguel | 4 |
| Gerador PlantUML + renderização | equipe | 5 |
| API Flask + front | Lays / equipe | 8 |

## Linguagem de entrada

```
Sistema Loja.                            # primeira frase: nome do sistema
Cliente é um ator.                       # atores devem ser declarados
"Realizar pagamento" é um caso de uso.   # opcional: casos podem ser implícitos
Cliente realiza Comprar.                 # associação ator -> caso
Comprar inclui "Realizar pagamento".     # <<include>>
Cupom estende Comprar.                   # <<extend>>
```

- Palavras-chave aceitam maiúsculas/minúsculas e `e` sem acento.
- Nomes com espaço vão entre aspas.
- `#` inicia um comentário.

## Fases do compilador

1. **Léxica:** rejeita caracteres que não pertencem à linguagem (`L01`).
2. **Sintática:** gramática em [Lark](https://github.com/lark-parser/lark). Gera os erros `E01` (frase fora da gramática) e `E02` (falta `Sistema <Nome>.`).
3. **Tabela de símbolos e modelo:** dois passes na árvore. O primeiro registra as declarações e as relações; o segundo cria os casos implícitos.
4. **Semântica:** erros `S01` a `S06` e avisos `W01` a `W03`.
5. **Geração:** o modelo vira PlantUML, e o PlantUML (Java) desenha o SVG localmente.

### Códigos de erro e aviso

| Código | Regra |
| --- | --- |
| L01 | Caractere inválido |
| E01 | Frase fora da gramática / frase incompleta |
| E02 | Falta `Sistema <Nome>.` na primeira frase |
| S01 | Nome declarado duas vezes |
| S02 | Mesmo nome declarado como ator e como caso |
| S03 | Quem realiza não é ator declarado |
| S04 | Ator usado onde se espera caso de uso |
| S05 | Caso inclui ou estende a si mesmo |
| S06 | Ciclo de inclusão |
| W01 | Relação repetida (aviso) |
| W02 | Ator sem nenhum caso (aviso) |
| W03 | Caso solto, sem ator nem inclui/estende (aviso) |

## Como executar

### No Google Colab (recomendado)

1. Abra `Compilador_Casos_de_Uso.ipynb` no Colab.
2. Use **Ambiente de execução > Executar tudo**.
3. A última célula abre a interface web dentro do notebook.

### Localmente

Requisitos: Python 3.10+, Java e Graphviz.

```bash
pip install -r requirements.txt
wget -O plantuml.jar https://github.com/plantuml/plantuml/releases/latest/download/plantuml.jar
jupyter notebook Compilador_Casos_de_Uso.ipynb
```

Fora do Colab, a interface fica em `http://localhost:5000`.

## API

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/` | Página com editor, lista de erros e diagrama |
| `POST` | `/compilar` | Recebe `{"codigo": "..."}` e devolve `{"ok", "plantuml", "svg", "erros", "avisos"}` |
