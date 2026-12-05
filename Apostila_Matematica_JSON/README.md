# Apostila de Matemática Básica – JSON

Conversão da apostila **Apostila_de_Matemática_Básica_CFN,_EAM,_EPCAR,_CN_Atualizada.pdf** para JSON, com as figuras de cada questão extraídas separadamente.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `apostila.json` | JSON principal. As imagens ficam referenciadas pelo caminho em `imagens/`. |
| `apostila_com_imagens_base64.json` | Mesmo conteúdo, mas com cada imagem embutida em `base64` (arquivo autossuficiente, ~7 MB). |
| `imagens/` | 405 figuras extraídas do PDF (JPEG/PNG), nomeadas por questão (`q0001_01.jpg`, `q0001_02.png`, ...). |

## Resumo

- **1.710 questões**
- **53 seções/assuntos**
- **405 imagens**
- **352 questões com pelo menos uma imagem**
- **1.710 gabaritos preenchidos**

## Estrutura do JSON

```json
{
  "titulo": "Apostila de Matemática Básica – CFN, EAM, EPCAR e CN",
  "total_questoes": 1710,
  "total_imagens": 405,
  "secoes": [
    {
      "nome": "Geometria Plana – Ângulos",
      "pagina_inicial_pdf": 154,
      "total_questoes": 32,
      "questoes": [
        {
          "id": "q1093",
          "secao": "Geometria Plana – Ângulos",
          "subsecao": null,
          "numero": 1,
          "fonte": "CFN 2014",
          "banca": "CFN",
          "ano": "2014",
          "pagina_pdf": 154,
          "enunciado": "Determine as medidas dos ângulos z, w, x e y.",
          "alternativas": {
            "a": "40º, 180º, 40º e 10º.",
            "b": "40º, 140º, 40º e 140º."
          },
          "gabarito": "B",
          "imagens": [
            {
              "arquivo": "imagens/q1093_01.jpg",
              "pagina_pdf": 154,
              "largura": 296,
              "altura": 150,
              "bbox": [49.7, 139.7, 184.4, 207.8]
            }
          ]
        }
      ]
    }
  ]
}
```

- `numero`: numeração da questão dentro da seção, como no PDF.
- `fonte`: banca e ano como aparecem no enunciado.
- `banca` / `ano`: campos derivados de `fonte`.
- `gabarito`: letra da alternativa correta (A–E).
- `imagens`: lista ordenada das figuras da questão. Cada item traz caminho, página do PDF, dimensões e coordenadas (`bbox`) no PDF.
- `alternativas_em_imagem`: presente apenas nas 8 questões cujas alternativas são imagens (gráficos/diagramas). Nesses casos, a lista `imagens` segue a ordem do PDF (figura do enunciado, quando houver, seguida das alternativas).

## Observações

- As figuras foram extraídas diretamente dos objetos de imagem do PDF, sem recorte de tela, preservando a resolução original.
- Algumas figuras herdadas do PDF original trazem a marca d'água muito clara da apostila ao fundo; ela não foi removida para não perder qualidade.
- Fórmulas extraídas como texto (frações, radicais, expoentes) podem perder parte da formatação original. A figura, quando existe, preserva o desenho original.
- O JSON contempla as questões a partir da página 12 do PDF; capa, sumário, conteúdo programático e tabelas de “Top 10” ficaram de fora.
