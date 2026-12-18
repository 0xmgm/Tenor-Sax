# Sax Tenor em 4 Semanas

Site de estudo de sax tenor: plano de 4 semanas, leitura rítmica (Divisão), levadas brasileiras, teoria, dedilhado, repertório e a aba **Partituras**, onde você envia o PDF da banda para ouvir, tocar junto e treinar.

Nesta versão o **microfone funciona ao vivo**: nos testes de precisão a página ouve o seu sax e confere **a nota** e **o tempo** de cada ataque, com nota final de 0 a 100.

## Como publicar no GitHub Pages (uma vez só)

Faça pelo computador: é mais fácil arrastar a pasta.

1. Entre em [github.com](https://github.com) (a conta grátis serve).
2. Clique no **+** no alto da página e em **New repository**. Dê um nome (por exemplo `sax`), deixe **Public** e clique em **Create repository**.
3. Na página do repositório novo, clique em **uploading an existing file**.
4. Arraste para lá **tudo o que está dentro desta pasta**: o `index.html`, a pasta `lib` (com os 5 arquivos dela) e o `README.md`. O arquivo `.nojekyll` é opcional.
5. Clique em **Commit changes** e espere o envio terminar.
6. Vá em **Settings** › **Pages** (no menu da esquerda, em "Code and automation").
7. Em **Build and deployment**, em **Source**, escolha **Deploy from a branch**. Em **Branch**, escolha **main** e a pasta **/(root)**. Clique em **Save**.
8. Espere 1 ou 2 minutos e recarregue a página de Settings › Pages: o endereço do site aparece no topo, algo como `https://seu-usuario.github.io/sax/`. Abra esse endereço no celular e no computador.

Para atualizar depois: **Add file** › **Upload files**, arraste os arquivos novos (eles substituem os antigos) e **Commit changes**.

## Microfone

- Na primeira vez o navegador pergunta se o site pode usar o microfone: toque em **Permitir**.
- Faça a calibração uma vez em cada aparelho: **Divisão** › **Microfone** › **Calibrar com a caixa de som** (sem fone). Se estiver de fone, use **Calibrar tocando**.
- Deixe o aparelho a 1 ou 2 metros do sax. Fone com fio é o ideal: o clique e o acompanhamento não vazam para o microfone. Evite fone Bluetooth, que atrasa muito.
- A nota conferida é a **escrita** para o seu instrumento (sax tenor por padrão; dá para trocar em Plano › ajustes).
- Funciona no Chrome, Edge, Safari (iPhone, iPad e Mac) e Firefox atualizados. O microfone só liga com o site aberto em `https://` (o GitHub Pages já é).

## Partituras em PDF

- A leitura das notas do PDF é feita pelo Claude através da API da Anthropic, com a **sua chave**. Crie em [console.anthropic.com](https://console.anthropic.com/settings/keys) (Settings › API keys) e coloque créditos. Custa em torno de US$ 0,10 por página no Sonnet e US$ 0,20 no Opus.
- A chave fica guardada só no navegador do aparelho onde você a digitou. **Nunca** coloque a chave em arquivos do GitHub.
- A leitura automática pode errar algumas notas: compare com o PDF (botão "Ver o PDF"), use "Ler de novo" numa página ou corrija o texto em "Editar o texto (ABC)".
- Sem chave: mande o PDF para o Claude no chat, peça a partitura em formato ABC (uma voz `V:` por instrumento) e envie o arquivo `.abc` na aba Partituras.
- As partituras ficam guardadas no navegador de cada aparelho. Elas não vão para o GitHub.

## Seu progresso

O progresso do plano (exercícios marcados, BPMs, testes) fica salvo no navegador de cada aparelho. Para levar o progresso de um lugar para outro (da página do plano dentro do Claude para o site, ou do celular para o computador):

1. No aparelho de origem, vá em **Plano** › **ajustes** e toque em **Copiar backup**.
2. No destino, vá em **Plano** › **ajustes** › **Colar backup**, cole o texto e toque em **Restaurar**.

## Licenças

- [abcjs](https://github.com/paulrosen/abcjs) (MIT): desenho e tempo das partituras. Licença em `lib/abcjs-LICENSE.txt`.
- [pdf.js](https://github.com/mozilla/pdf.js) (Apache 2.0): leitura do PDF no navegador. Licença em `lib/pdfjs-LICENSE.txt`.
