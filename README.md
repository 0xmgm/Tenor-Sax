# Sax Tenor em 4 Semanas

Versão do site: aparece ao lado do nome, no topo (V1, V2…). Se depois de atualizar no GitHub o número não mudar, recarregue com Cmd+Shift+R.

Site de estudo de sax tenor: plano de 4 semanas, leitura rítmica (Divisão), levadas brasileiras, teoria, dedilhado, repertório e a aba **Partituras**, onde você treina as músicas da banda.

O **microfone funciona ao vivo**: a página ouve o seu sax e confere **a nota** e **o tempo** de cada ataque, com nota final de 0 a 100.

## Partituras: o que dá para fazer (V2)

- **Player em cima da partitura**, fixo no topo enquanto você rola: Ouvir, Treinar, Pausar/Continuar, Parar, andamento e opções.
- **Ouvir** toca as notas e os tempos da partitura, seguindo repetições, casas (1ª e 2ª), D.S., D.C., Coda e Fine. Uma linha vermelha (o cursor) anda pela partitura.
- **Escolher de onde tocar a qualquer momento**: toque no espaço de um compasso (ou no número dele). Parado, o início vai para lá; tocando, a música pula para lá.
- **Dedilhado**: toque numa nota.
- **Treinar**: o cursor anda com o metrônomo (a contagem respeita a anacruse) enquanto você toca. No fim: nota, notas certas, tempo e o mapa de onde você acertou e errou. Se parar no meio, a nota vale até onde você tocou.
- **Gravação do treino**: todo treino com microfone fica gravado. Ouça **a sua gravação** (com o cursor andando), **a versão certa** ou **as duas juntas** (com um controle de equilíbrio). Toque num compasso do resultado para ouvir só aquele trecho, seu e certo. As 8 gravações mais recentes de cada parte ficam guardadas no navegador; dá para baixar em WAV.

## Como publicar no GitHub Pages (uma vez só)

Faça pelo computador: é mais fácil arrastar a pasta.

1. Entre em [github.com](https://github.com) (a conta grátis serve).
2. Clique no **+** no alto da página e em **New repository**. Dê um nome (por exemplo `sax`), deixe **Public** e clique em **Create repository**.
3. Na página do repositório novo, clique em **uploading an existing file**.
4. Arraste para lá o `index.html` e o `README.md`. O `index.html` é o que importa: o site inteiro está nele. A pasta `lib` é opcional (só serve para mostrar PDFs guardados no site; sem ela, o site busca o mesmo programa na internet).
5. Clique em **Commit changes** e espere o envio terminar.
6. Vá em **Settings** › **Pages** (no menu da esquerda, em "Code and automation").
7. Em **Build and deployment**, em **Source**, escolha **Deploy from a branch**. Em **Branch**, escolha **main** e a pasta **/(root)**. Clique em **Save**.
8. Espere 1 ou 2 minutos e recarregue a página de Settings › Pages: o endereço do site aparece no topo, algo como `https://seu-usuario.github.io/sax/`. Abra esse endereço no celular e no computador.

Para atualizar depois: na página do repositório, em cima da lista de arquivos, clique em **Add file** › **Upload files**, arraste o `index.html` novo (ele substitui o antigo) e clique em **Commit changes**. Espere 1 ou 2 minutos e recarregue o site com Cmd+Shift+R.

## Microfone

- Na primeira vez o navegador pergunta se o site pode usar o microfone: toque em **Permitir**.
- Faça a calibração uma vez em cada aparelho: **Divisão** › **Microfone** › **Calibrar com a caixa de som** (sem fone). Se estiver de fone, use **Calibrar tocando**.
- Deixe o aparelho a 1 ou 2 metros do sax. Fone com fio é o ideal: o clique e o acompanhamento não vazam para o microfone. Evite fone Bluetooth, que atrasa muito.
- A nota conferida é a **escrita** para o seu instrumento (sax tenor por padrão; dá para trocar em Plano › ajustes).
- Funciona no Chrome, Edge, Safari (iPhone, iPad e Mac) e Firefox atualizados. O microfone só liga com o site aberto em `https://` (o GitHub Pages já é).

## Partituras (de graça)

- As notas do PDF são lidas pelo **Leitor de partituras**, uma página dentro do Claude: [abrir o Leitor](https://claude.ai/artifact/NSNdS9RafC6gSgZmuCj57B). A leitura usa o seu plano do Claude (conta no limite de uso, como uma conversa) e **não cobra nada à parte**. Não precisa de chave nem de cartão.
- No Leitor: envie o PDF ou fotos, marque as páginas da música e toque em **Ler as notas**. Na primeira vez o Claude pergunta se a página pode usar o seu plano e mandar imagens: toque em **Permitir**.
- Confira as notas ao lado da página. Se um compasso não fechar, o Leitor avisa e pede a correção para o Claude.
- Para trazer a música para o site: escreva uma vez o endereço do seu site no Leitor e toque em **Abrir no meu site**. A música aparece sozinha em Partituras. Ou toque em **Copiar o texto** e cole em Partituras › **Colar as notas**.
- O link abre no seu navegador padrão. Se você treina em outro navegador, use Copiar e Colar.
- Com **Precisão máxima** ligada (o padrão), o Claude lê cada linha duas vezes, sem uma leitura ver a outra. Onde elas discordam, ele decide olhando o original ampliado, e no fim compara cada linha com o original. Isso pega quase todos os erros, mas nenhuma leitura automática é garantida: se um compasso ainda vier errado, use **Corrigir estes compassos** no Leitor ou **Corrigir notas (texto ABC)** no site.
- As partituras ficam guardadas no navegador de cada aparelho. Elas não vão para o GitHub.

## Seu progresso

O progresso do plano (exercícios marcados, BPMs, testes) fica salvo no navegador de cada aparelho. Para levar o progresso de um lugar para outro (da página do plano dentro do Claude para o site, ou do celular para o computador):

1. No aparelho de origem, vá em **Plano** › **ajustes** e toque em **Copiar backup**.
2. No destino, vá em **Plano** › **ajustes** › **Colar backup**, cole o texto e toque em **Restaurar**.

## Licenças

- [abcjs](https://github.com/paulrosen/abcjs) (MIT): desenho e tempo das partituras (vai dentro do `index.html`). Licença em `lib/abcjs-LICENSE.txt`.
- [pdf.js](https://github.com/mozilla/pdf.js) (Apache 2.0): mostra os PDFs guardados no navegador. Licença em `lib/pdfjs-LICENSE.txt`.
