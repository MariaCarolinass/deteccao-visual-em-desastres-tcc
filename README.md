# Detecção de civis, socorristas e animais em imagens de desastres utilizando visão computacional

Trabalho de Conclusão de Curso de **Maria Carolina de Sousa Soares**, orientado pelo **Prof. Dr. Helton Maia Peixoto**. Bacharelado em Ciências e Tecnologia, com ênfase em Computação Aplicada, Escola de Ciências e Tecnologia da UFRN, 2026.

## Sobre o trabalho

O TCC avalia modelos de detecção de objetos em imagens de inundações urbanas e rurais. O estudo usa um conjunto anotado com seis classes e compara dez variantes das famílias YOLO11, YOLO26 e RF-DETR. Nas condições avaliadas, o RF-DETR Medium obteve o maior mAP@0.5 de validação (0,9501), e o YOLO26n apresentou a menor latência média entre os seis modelos cronometrados na GPU Tesla T4 (10,52 ms). O texto discute como a sobreposição de imagens entre subconjuntos e os exemplos sintéticos na avaliação limitam a interpretação desses resultados.

![Na validação, o RF-DETR Medium obteve 0,9501 em mAP@0.5 e 0,5937 em mAP@0.5:0.95. O YOLO26m obteve 0,8134 e 0,4482, respectivamente.](figuras/CAP4/comparacao_rfdetr_yolo26m_map.png)

Comparação entre RF-DETR Medium e YOLO26m no conjunto de validação, nas épocas de maior mAP@0.5 disponível para cada modelo. A imagem corresponde ao painel (a) da Figura 30 do TCC.

## Publicação e recursos

- [PDF compilado a partir dos fontes deste repositório](main.pdf)
- [Versão oficial e registro bibliográfico no Repositório Institucional da UFRN](https://repositorio.ufrn.br/items/a342e355-b662-4e1c-92dd-4b35ad4742d2)
- [Código e documentação do Urban Disaster Monitor](https://github.com/MariaCarolinass/urban-disaster-monitor)
- [Conjunto de dados v4 no Roboflow Universe](https://universe.roboflow.com/ufrnprojects-xlut9/urban-disaster-monitor/dataset/4) · [Conjunto de dados no Kaggle](https://www.kaggle.com/datasets/mariacsoares/urban-disaster-object-detection-dataset/data)
- [Demonstração interativa](https://huggingface.co/spaces/carolinasoares/urban-disaster-monitor-v2)

## Compilação

Use uma distribuição LaTeX com `latexmk`, pdfLaTeX, BibTeX, abnTeX2, suporte a português do Brasil e as fontes Latin Modern e CM-Super. Na raiz do projeto, execute o comando abaixo. O resultado é `main.pdf`.

```sh
latexmk -pdf -halt-on-error main.tex
```

O documento começa em `main.tex`. Capítulos, elementos pré-textuais e apêndices ficam em `textuais/`, `pre-textuais/` e `pos-textuais/`. A bibliografia fica em `bibliografia/` e as imagens em `figuras/`.

O [GitHub Actions](https://github.com/MariaCarolinass/deteccao-visual-em-desastres-tcc/actions/workflows/latex.yml) verifica a compilação nos envios e nas propostas de alteração para `main`.

## Como citar

SOARES, Maria Carolina de Sousa. **Detecção de civis, socorristas e animais em imagens de desastres utilizando visão computacional.** 2026. Trabalho de Conclusão de Curso (Bacharelado em Ciências e Tecnologia) — Universidade Federal do Rio Grande do Norte, Natal, 2026. [Registro na UFRN](https://repositorio.ufrn.br/items/a342e355-b662-4e1c-92dd-4b35ad4742d2).

Os metadados para citação estão em [CITATION.cff](CITATION.cff).

## Créditos

O Apêndice B reúne os créditos das imagens do Roboflow Universe. As demais fontes são indicadas nas legendas e notas do TCC. O modelo LaTeX original credita Helton Pierre e Gisliany Alves. Os arquivos do abnTeX2 em `lib/` incluem os avisos de licença do pacote.

## Licença

O texto do TCC e as figuras originais sobre as quais a autora detém direitos são disponibilizados sob CC BY 4.0, conforme o arquivo [LICENSE.md](LICENSE.md). A licença do conjunto de dados está descrita na metodologia.

Para reutilizar imagens de terceiros, fotografias dos apêndices, o brasão ou a ficha catalográfica, consulte os créditos e as condições dos respectivos titulares.
