# Checklist de visitas técnicas a instalações elétricas

Protótipo estático, em português, criado a partir das tipologias e pontos de verificação do modelo Excel fornecido. Pode ser publicado como site estático no GitHub Pages.

## Utilização

1. Abra `index.html` num navegador ou publique a pasta no GitHub Pages.
2. Preencha a identificação e o resumo da visita.
3. Use **Adicionar infraestrutura** para escolher uma tipologia. Pode criar quantas instâncias precisar, por exemplo, um registo separado para cada quadro elétrico.
4. Em cada ponto, selecione o estado com os botões **OK**, **NOK**, **Acompanhar** ou **N/A**. Os pontos novos começam em **OK**. Também pode acrescentar pontos de verificação.
5. Use **Câmara** ou **Galeria** abaixo da identificação da infraestrutura para adicionar uma imagem geral do local. Pode também adicionar fotografias individuais em cada ponto de verificação. As imagens aparecem no relatório e são reduzidas para caber melhor no armazenamento do navegador.
6. Em **Gerar relatório**, escolha **Documento Word (.docx)**, **Guardar como PDF** ou **Imprimir**. Para PDF, selecione «Guardar como PDF» na janela de impressão do navegador.

Em **Exportar dados**, escolha **Excel (.xlsx)** para obter uma folha de resumo e uma folha por infraestrutura, ou **Cópia de segurança (.json)** para guardar e importar depois os registos e fotografias.

O relatório final começa por uma página **01 / Identificação**, com os dados da visita, a contagem por estado e a classificação **OK ÷ (OK + NOK)**. Os estados **Acompanhar** e **N/A** ficam fora desta percentagem. O detalhe de cada infraestrutura usa cabeçalho, cartões e linhas formatadas e começa numa página própria.

Os dados e fotografias são guardados no armazenamento local do navegador e neste dispositivo. **Exportar dados** cria uma cópia JSON que inclui as imagens e pode importar noutro navegador ou dispositivo. A publicação no GitHub Pages não sincroniza os registos entre utilizadores.

## Publicar no GitHub Pages

1. Crie um repositório GitHub e carregue os ficheiros desta pasta para a raiz do repositório.
2. No repositório, abra **Settings → Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch principal e a pasta **/(root)**.
4. Guarde. O GitHub apresenta o endereço do site na mesma página quando a publicação terminar.

## Tipologias incluídas

- Posto de Transformação
- Quadro elétrico
- Bateria de condensadores
- Gerador
- Pára-raios
- Impedância da malha de defeito
- Medições elétricas
- Nota adicional
- Outra ocorrência
- Checklist personalizada

O ficheiro `app.js` contém as listas editáveis de pontos por tipologia. `styles.css` e `index.html` definem o aspeto e a estrutura da aplicação.
"# Inspe-o-TRE" 
