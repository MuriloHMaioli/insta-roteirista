# Insta Roteirista 🎬

Uma skill para o Claude que escreve **roteiros de Reels virais** para Instagram (e YouTube Shorts), em português do Brasil.

Você conversa com o Claude e ele:

1. **Pesquisa temas em alta** (ferramentas de IA, gestão e pessoas, curiosidades de IA) ou parte de uma ideia sua;
2. Pergunta o **objetivo** do vídeo: curtida, salvamento, comentário, compartilhamento ou ganhar seguidores;
3. Pergunta o **estilo** (normal ou storytelling persuasivo) e a **duração** (45, 60 ou 90 segundos);
4. Escolhe um entre **40 modelos de roteiro** baseados em Reels que viralizaram;
5. Entrega o roteiro pronto para gravar: **gancho, desenvolvimento e CTA**, com as fontes da pesquisa;
6. Se você quiser, gera **legenda, hashtags e metadados** para o Instagram e o YouTube Shorts.

---

## Como instalar

### Opção 1: Claude Code (recomendado, com atualizações automáticas)

No Claude Code, rode os dois comandos:

```
/plugin marketplace add MuriloHMaioli/insta-roteirista
```

```
/plugin install insta-roteirista@insta-roteirista
```

Pronto. Para receber versões novas depois:

```
/plugin marketplace update insta-roteirista
```

### Opção 2: Claude.ai ou app desktop do Claude

1. Baixe o arquivo **`insta-roteirista.zip`** na página de [Releases](https://github.com/MuriloHMaioli/insta-roteirista/releases/latest).
2. No Claude, abra **Configurações → Capacidades** e confirme que as **Skills** estão ativadas.
3. Clique em **Enviar skill** e selecione o `.zip` que você baixou (não precisa descompactar).

> Para a pesquisa de temas em alta funcionar, deixe a **busca na web** ativada no Claude.

### Opção 3: Instalação manual no Claude Code

Copie a pasta `skills/insta-roteirista` para `~/.claude/skills/` (no Windows: `C:\Users\SEU-USUARIO-DO-WINDOWS\.claude\skills\`).

---

## Como usar

É só pedir com suas palavras. Por exemplo:

- *"Cria um roteiro de Reels pra mim"*
- *"Quero um vídeo curto sobre produtividade com IA"*
- *"Me ajuda com um gancho pro meu próximo Reels"*

O Claude vai fazendo uma pergunta por vez até chegar no roteiro.

---

## O que tem aqui

```
skills/insta-roteirista/
├── SKILL.md                              ← o fluxo e as regras do roteirista
└── references/
    └── modelos-roteiros-virais.md        ← os 40 modelos de roteiro
```

## Sugestões e problemas

Encontrou algo estranho ou tem uma ideia? Abra uma [issue](https://github.com/MuriloHMaioli/insta-roteirista/issues).
