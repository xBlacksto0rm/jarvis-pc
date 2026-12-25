# JARVIS PC — assistente pessoal para Windows

Projeto próprio, inspirado no estilo do vídeo: pílula HUD flutuante no topo da tela
(reloginho, estado, sempre por cima), painel expansível com reator circular animado
que pulsa ao ouvir/falar, cartões de clima, notícias, calendário e tarefas.

## Como usar
1. Tenha o Python instalado (python.org, marque "Add Python to PATH").
2. Dê dois cliques em **run.bat** — ele instala as dependências sozinho na primeira vez.
3. Para a IA responder qualquer pergunta, coloque sua chave gratuita do Gemini
   (a mesma de antes) num arquivo `chave-gemini.txt` nesta pasta, só a chave na
   primeira linha. Nunca compartilhe esse arquivo.

## Voz fluida
A voz falada usa **edge-tts neural pt-BR** (voz natural, nada robótica), com fila
para não cortar frases e sem travar a interface. Sem internet, cai para a voz
offline do Windows (pyttsx3). Troque a voz em `config.json`:
`pt-BR-AntonioNeural` (masculina), `pt-BR-FranciscaNeural` (feminina) ou
`pt-BR-ThalitaMultilingualNeural`.

## Comandos (voz ou texto)
- Diga **"Jarvis"** para acordar, depois o comando. Ou clique em 🎙 Falar / digite.
- "que horas são", "que dia é hoje", "como está o clima", "notícias"
- "abre o Chrome / Steam / Spotify / YouTube…", "pesquisa por …"
- "toca … no YouTube", "volume para 50", "aumenta o volume", "mudo"
- "anota a tarefa …", "minhas tarefas", "calendário"
- Qualquer outra pergunta vai para a IA Gemini (com a chave).

## Configuração (`config.json`)
Cidade/latitude/longitude do clima, voz, velocidade da voz e palavra de ativação.
Erros ficam em `jarvis-erros.log`.

## V2 — microfone
Se ele não ouvir: abra o painel (setinha), escolha o microfone certo na
lista, clique em "Testar microfone" e fale — a barrinha de nível tem que
mexer. Confira também Configurações do Windows > Privacidade > Microfone
(permitir acesso e permitir que aplicativos da área de trabalho usem).

## Atualizações automáticas
O Jarvis PC verifica atualizações no GitHub (xBlacksto0rm/jarvis-pc) ao abrir
e avisa quando tem versão nova. Dá para desligar em "Atualizações
automáticas" no painel, ou verificar na hora em "Verificar atualizações".
Configurações, chave do Gemini e tarefas são preservadas na atualização.

## Voz estilo Jarvis
Voz padrão britânica calma (en-GB-RyanNeural) com efeito de timbre
(grave elegante, equalização quente, reverb curto de sala e compressão).
É uma aproximação de estilo, sem clonar a voz de nenhum ator/dublador real.
Troque a voz e a intensidade do efeito no painel, com "Ouvir exemplo".

## Meus programas
Cadastre nome + caminho/atalho no painel (ex.: calculadora) e diga
"Jarvis, abre a calculadora". Já vem com Calculadora, Bloco de Notas,
Explorador e Paint, editáveis. O cadastro fica no config.json e é
preservado nas atualizações.
