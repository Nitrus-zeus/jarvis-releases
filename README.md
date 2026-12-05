# Jarvis — assistente pessoal com IA para Windows

O Jarvis é um assistente que mora no **topo da tela do seu PC**, como uma pílula discreta. Você chama dizendo
**"Ei, Jarvis"** (ou por um atalho), pede o que precisa por voz ou por texto e ele responde **falando**.

Ele pesquisa, organiza o seu dia, lembra das coisas, controla o PC e a música, avisa o que é importante e conversa
em português do Brasil.

### ⬇️ [Baixar o Jarvis grátis (versão mais nova)](https://github.com/Nitrus-zeus/jarvis-releases/releases/latest)

Na página que abrir, clique em **`Jarvis-Setup-x.y.z.exe`** (em "Assets").

---

## Para que serve

**Conversa por voz**
- "Ei, Jarvis" reconhecido no próprio PC: nada vai para a internet até você chamar.
- Conversa contínua: depois de responder ele continua ouvindo, sem precisar chamar de novo.
- Dá para interromper falando "Jarvis!" enquanto ele fala.

**Pesquisa e respostas**
- Pesquisa na internet e responde com as fontes.
- Lê o que está na tela ("o que tem na minha tela?").
- Resume e responde sobre PDF, Word, Excel e PowerPoint.
- Contas, conversões e perguntas rápidas.

**Organização**
- Lembretes, timers, cronômetro, tarefas, notas e hábitos (com nível e XP).
- Agendas do Google, Outlook e iCloud (Google e Outlook pedem um cadastro técnico na primeira vez).
- Resumo do dia e rotinas ("bom dia" pode abrir o clima, a agenda e a música de uma vez).
- Rotinas automáticas: quando chega uma notificação, quando você abre o PC, quando o disco enche…

**Memória**
- Guarda o que você pede para lembrar em notas no seu PC (no estilo do Obsidian), com um mapa das ligações.

**No PC**
- Abre programas, pastas e sites.
- Toca música no Spotify e controla mídia e volume.
- Diagnóstico do PC (o que está pesando, espaço, erros) e programas que abrem com o Windows.
- Otimizar o PC em níveis (básica, completa, máxima), com relatório de antes e depois e botão de desfazer:
  limpeza, liberar memória, plano de energia no máximo só na tomada, drivers recentes pelo Windows Update e
  componentes da Microsoft (Visual C++, .NET, DirectX). Tudo só depois do seu "sim".
- Painéis de clima, sistema, temperaturas, internet e tarefas, com tamanho da letra ajustável.
- Gravação de tela e uma "gaveta" para guardar arquivos à mão; link do YouTube copiado vira um botão para baixar o vídeo.
- Visual: entalho preto ou branco, colado no topo, solto como ilha ou escondido no canto da tela.

**Mensagens**
- WhatsApp e e-mail, **sempre mostrando o destinatário e o texto e esperando o seu "sim"** antes de enviar.

**Redes e segurança** (para quem trabalha com TI)
- Consulta de IP, domínio, URL e hash (VirusTotal, Shodan, WHOIS) e calculadora de sub-rede.
- Falhas (CVEs) dos produtos que você usa e boletim diário de notícias de segurança.
- Vigia de ping: avisa quando um equipamento cai ou volta.

**Trânsito**
- Rotas com trânsito em tempo real e ocorrências no caminho (com uma chave grátis da TomTom).

**E mais:** uso pelo celular na mesma rede, IAs reservas (Claude, ChatGPT e Gemini) caso a principal falhe e um
modo imersivo que narra os acontecimentos em tela cheia.

---

## Do que você precisa

- **Windows 10 ou 11** (64 bits).
- **Uma chave grátis da Groq**, a inteligência do Jarvis. Crie em [console.groq.com](https://console.groq.com/keys):
  a configuração inicial explica o passo a passo e testa a chave.
- **Microfone** (opcional): sem ele, use os atalhos e o texto.
- **Placa de vídeo NVIDIA** (opcional): com ela, o Jarvis baixa sozinho a **voz própria dele** (cerca de 3,8 GB;
  precisa de uns 13 GB livres durante a instalação). Sem NVIDIA, ele fala com a voz do Windows.

Outras chaves (VirusTotal, TomTom, Gemini…) são opcionais e entram depois, em Configurações.

## Como instalar

1. Baixe o **`Jarvis-Setup-x.y.z.exe`** na [página de versões](https://github.com/Nitrus-zeus/jarvis-releases/releases/latest).
2. O Windows pode mostrar **"O Windows protegeu o computador"**. Isso acontece porque o instalador ainda não tem
   assinatura digital. Clique em **Mais informações → Executar assim mesmo**.
3. O instalador é narrado e instala em `C:\Users\<você>\Jarvis\Programa` (dá para trocar a pasta).
4. Na primeira abertura, a **configuração inicial** pede o seu nome, a cidade, a chave da Groq, o WhatsApp para
   avisos (opcional), o microfone e se o Jarvis abre junto com o Windows.

**Atalhos:** `Ctrl + Alt + J` para falar · `Ctrl + Alt + O` para abrir o painel.

## Atualizações

O Jarvis procura versões novas **aqui** sozinho (1 minuto depois de abrir e a cada 6 horas). Quando sai uma, aparece
**"Atualização disponível"** com o botão **"Baixar e instalar"**. Antes de instalar, ele confere se o arquivo
baixado é exatamente o publicado (tamanho e SHA-512). Os seus dados e configurações continuam.

## Privacidade

- As chaves de API ficam **criptografadas** no seu PC.
- Os seus dados ficam na pasta `dados`, dentro da pasta de instalação. Atualizar ou desinstalar **não apaga** essa pasta.
- O "Ei, Jarvis" é reconhecido no próprio PC.
- O que você pede vai para a IA que você configurou (Groq e, se você ligar, as reservas). Tela e arquivos só saem do
  PC quando você pede.
- Enviar mensagem, desligar o PC, apagar ou fechar algo: o Jarvis **sempre pergunta antes**.
- O Jarvis não tem conta, propaganda nem telemetria: não envia dados de uso para ninguém.

## 💡 Sugestões são bem-vindas

Tem uma ideia, sentiu falta de alguma função ou encontrou um erro?
**[Abra uma sugestão aqui](https://github.com/Nitrus-zeus/jarvis-releases/issues/new)** (precisa de uma conta grátis
do GitHub).

Ajuda muito contar:
- o que você queria fazer;
- o que aconteceu (se for um erro);
- a versão do Jarvis (aparece no topo da tela de Configurações).

As sugestões ajudam a decidir o que entra nas próximas versões.

## O que ainda não vem no instalador

- **Câmeras de segurança** (vigia do portão, recepção de entregadores): funcionam no PC original, mas precisam de
  componentes extras que ainda não são instalados automaticamente.
- **Mapa offline**: hoje a busca de lugares sem chave usa um mapa de Minas Gerais que não vai junto. As rotas com a
  TomTom funcionam em qualquer lugar.

---

## Licença

- O Jarvis é **grátis para uso pessoal e não comercial**. Este repositório tem só os instaladores; o código não é
  aberto.
- A voz do Jarvis é para uso **dentro do Jarvis**. Não extraia nem reutilize a voz em outros projetos.
- Projeto independente, sem ligação com marcas, estúdios ou personagens de ficção.

### Componentes de terceiros

O Jarvis usa componentes de código aberto, cada um com a sua licença:

- [Electron](https://www.electronjs.org/) (MIT)
- [openWakeWord](https://github.com/dscripka/openWakeWord): modelos do "Ei, Jarvis" (CC BY-NC-SA 4.0, uso **não comercial**)
- [ONNX Runtime Web](https://onnxruntime.ai/) (MIT)
- [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS) (Apache-2.0) e faster-qwen3-tts (MIT), na voz local
- [PyTorch](https://pytorch.org/) (BSD-3-Clause) e Python 3.11 (PSF), na voz local
- [7-Zip](https://www.7-zip.org/) (`7za.exe`, GNU LGPL; o código-fonte está em 7-zip.org)
- [Baileys](https://github.com/WhiskeySockets/Baileys) (MIT), [pdf.js](https://mozilla.github.io/pdf.js/) (Apache-2.0),
  fflate (MIT), koffi (MIT), qrcode (MIT)
