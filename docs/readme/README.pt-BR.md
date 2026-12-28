# Octoffice (Português do Brasil)

[English](../../README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Español](README.es.md) · [Français](README.fr.md) · **Português (Brasil)** · [Deutsch](README.de.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Türkçe](README.tr.md)

**Um aplicativo para PC que monta a sua própria equipe de IA: organize Claude, ChatGPT, Gemini, DeepSeek e outras IAs na estrutura que você quiser.**

> **Esta é uma prévia gratuita (versão de teste).** Ela ainda está em desenvolvimento, então recursos e telas mudam com frequência e pode haver erros. O preço e as condições da versão final podem ser diferentes.

## O que é o Octoffice?

O Octoffice é um aplicativo de PC para Windows que permite **organizar várias IAs, como Claude, ChatGPT/Codex, Gemini e DeepSeek, como os departamentos de uma empresa.** Pretendemos continuar adicionando mais IAs.

- **Sua própria estrutura:** crie pastas de departamento, coloque nelas chats líderes e chats da equipe e adicione chats de execução abaixo de cada um. Monte sua equipe como quem desenha um organograma.
- **A IA certa para cada função:** escolha a IA que combina com o trabalho de cada chat e troque quando quiser.
- **Os líderes distribuem o trabalho:** uma IA líder envia instruções aos chats abaixo dela. Cada chat começa a trabalhar na hora, e o relatório sobe automaticamente quando termina. O trabalho pode descer vários níveis e ir para muitos chats ao mesmo tempo.
- **Você decide o que importa:** instruções trocadas entre IAs não valem como sua aprovação. Por padrão, o app pergunta a você antes de uploads, envios, pagamentos e exclusões. A frequência depende do modo de permissão escolhido e do que você marcou como "Always allow"; no modo "Ignore permissions", a maioria das ações é executada sem perguntar.
- **Cada função guarda seu contexto:** cada chat tem seu próprio histórico de conversa e sua pasta de trabalho.
- **Uma só tela, e também o celular:** veja num relance quem está trabalhando e quem espera aprovação, e consulte ou aprove pelo celular.
- **Sem custo pelo aplicativo (prévia):** o Octoffice usa as assinaturas, os créditos ou as chaves de API que você já tem em cada IA. Não há nada a mais para pagar pelo aplicativo.

### Exemplo de estrutura

```
📁 Minha empresa
 ├─ 🧑‍💼 Líder geral (Claude)
 │
 ├─ 📁 Equipe de marketing
 │   ├─ 🧑‍💼 Líder de marketing (Claude)
 │   ├─ ✍️ Responsável pelo blog (Gemini)
 │   │   └─ 🛠 Redação de posts (DeepSeek)
 │   └─ 🎬 Responsável pelo YouTube (Claude)
 │       ├─ 🛠 Redação de roteiros (Claude)
 │       └─ 🛠 Criação de miniaturas (Gemini)
 │
 └─ 📁 Equipe de desenvolvimento
     ├─ 🧑‍💼 Líder de desenvolvimento (Claude)
     └─ 📱 Responsável pelo app de compras (Claude)
         ├─ 🛠 Criação do app (Codex)
         └─ 🛠 Revisão do app (Gemini)
```

As instruções descem e os relatórios sobem.

## Download

Baixe a versão mais recente na página de [Releases](https://github.com/RyanLRyou/octoffice/releases).

| Arquivo | Descrição |
|---|---|
| `Octoffice-PC-r169-….exe` | Aplicativo de PC para Windows |
| `Octoffice-Phone-….apk` | Aplicativo para celular Android (opcional) |

## Requisitos

- Windows 10 ou 11 (64 bits). Sem placa de vídeo, ou se o driver de vídeo tiver problemas, o aplicativo desenha a tela com a CPU ("WARP" aparece na barra de título e pode ficar um pouco mais lento).
- Uma conta em cada IA que você quiser usar (assinatura, créditos ou chave de API): pelo menos uma entre Claude, ChatGPT, Gemini, DeepSeek e outras
- Para o aplicativo de celular: um celular Android

## Instalação e primeira execução

1. Baixe o arquivo `.exe` para PC em Releases e execute-o.
2. O Windows pode mostrar o aviso "O Windows protegeu o computador", porque o aplicativo ainda não tem assinatura de código. Clique em "Mais informações" e depois em "Executar assim mesmo".
3. Na primeira tela, clique em "Sign in" em cada IA que quiser usar. A página oficial de login de cada empresa será aberta. Se faltar alguma ferramenta de IA necessária, o aplicativo mostra como instalar.
4. O aplicativo está disponível em 12 idiomas (os mesmos deste README). Todos, exceto inglês e coreano, são rascunhos traduzidos por IA. No início ele segue o idioma do Windows; você pode mudar em Configurações › Idioma da tela (Settings › Display language).

## Aplicativo de celular (opcional)

1. Baixe o arquivo `.apk` em Releases e instale no celular. Talvez seja preciso permitir a instalação de aplicativos de fontes desconhecidas.
2. No aplicativo de PC, abra Settings › Phone & other PCs e clique em "Start remote connection".
3. Faça o pareamento de uma destas duas formas.
   - **QR:** clique em "Connect with the phone QR" e aponte a câmera do celular para o código QR na tela do PC.
   - **USB:** conecte o celular por USB, permita a depuração USB e clique em "Send the invitation to the Galaxy connected by USB".
4. Ative "Connect from anywhere" para conectar mesmo quando o celular não estiver na mesma rede Wi-Fi.

## Se você usou uma prévia anterior (r169-273 ou mais antiga)

- Na primeira execução da nova versão para PC, seus dados são copiados para uma nova pasta (`%LOCALAPPDATA%\Octoffice`). A pasta antiga (`%LOCALAPPDATA%\WoneLabsWorkspace`) é mantida, não excluída.
- O aplicativo de celular mudou de nome, então **é preciso instalar o novo aplicativo e fazer o pareamento novamente.** Remova o antigo depois de confirmar que o novo funciona.

## Dados e privacidade

- Suas conversas e configurações ficam salvas apenas no seu PC (`%LOCALAPPDATA%\Octoffice`). Elas não são enviadas aos servidores do desenvolvedor.
- Com "Connect from anywhere" ativado, a conexão com o celular pode passar por um servidor de retransmissão público. O conteúdo é criptografado, e esse servidor não consegue lê-lo. As notificações que ativam o celular enviam apenas um sinal, sem conteúdo das conversas.
- O login é feito pela ferramenta oficial de cada empresa de IA. O aplicativo lê os dados de login salvos pelo Claude Code somente para consultar ou usar créditos de redefinição do limite de uso do Claude, envia esses dados apenas à Anthropic e não os armazena. Se você adicionar outras contas, os arquivos de login delas ficam na pasta de dados do aplicativo no seu PC.
- O que você envia a uma IA está sujeito aos termos e à política de privacidade dessa empresa.

## Termos da prévia

- Esta prévia é oferecida gratuitamente para testes pessoais, **no estado em que se encontra, sem garantia.**
- O desenvolvedor não se responsabiliza por perda de dados ou danos causados pelo uso do aplicativo. Mantenha seus próprios backups dos arquivos importantes.
- Não redistribua, venda, descompile nem modifique os arquivos de instalação. Para compartilhar, envie o endereço deste repositório.
- A prévia pode mudar ou ser encerrada sem aviso.

## Contato

Relate problemas ou envie sugestões nos [Issues](https://github.com/RyanLRyou/octoffice/issues) deste repositório. Os Issues são públicos, então oculte informações pessoais e qualquer dado sensível nas capturas de tela.

---

© WoneLabs. Este repositório contém apenas arquivos de instalação; o código-fonte não é publicado.
