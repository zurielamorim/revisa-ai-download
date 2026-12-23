# Revisa AI

Extensão para o Google Chrome que corrige o português enquanto você escreve, usando
inteligência artificial (OpenAI ou Google Gemini). Funciona em qualquer site, com atenção
especial ao **Gmail**, ao **Google Chat** e ao **WhatsApp Web**.

Enquanto você digita, ela sublinha os erros no próprio texto:

- **vermelho** = erro de ortografia (ex.: `amanha` → `amanhã`);
- **azul** = gramática, concordância ou pontuação (ex.: `eu vai` → `eu vou`).

Clique na palavra sublinhada para ver a sugestão e aplicá-la com um clique.

Quer revisar um trecho inteiro? **Selecione o texto** (ou aperte **Ctrl + A**) e use a barrinha
que aparece: **Corrigir** arruma ortografia e gramática sem mudar suas palavras; **Melhorar**
reescreve para ficar mais natural; **Tom** deixa a mensagem mais amigável, espontânea ou
formal. Veja [Corrigir ou melhorar um trecho inteiro](#corrigir-ou-melhorar-um-trecho-inteiro).

---

## Sumário

1. [Antes de começar](#1-antes-de-começar)
2. [Baixar a extensão](#2-baixar-a-extensão)
3. [Instalar no Chrome](#3-instalar-no-chrome)
4. [Criar e colar a chave da IA (API key)](#4-criar-e-colar-a-chave-da-ia-api-key)
5. [Usar no dia a dia](#5-usar-no-dia-a-dia)
6. [Atualizar para uma versão nova](#6-atualizar-para-uma-versão-nova)
7. [Problemas comuns](#7-problemas-comuns)
8. [Privacidade](#8-privacidade)
9. [Download oficial e licença](#9-download-oficial-e-licença)

---

## 1. Antes de começar

Você vai precisar de:

- **Google Chrome** instalado no computador. Outros navegadores baseados no Chrome (Edge,
  Brave) costumam funcionar com os mesmos passos, mas o testado é o Chrome.
- **Uma chave de API** da OpenAI **ou** do Google Gemini. É ela que permite à extensão usar a
  IA. O passo 4 explica como criar.

> **Custo:** cada verificação de texto é uma chamada à IA, e a conta é cobrada de quem é dono
> da chave. Cada pessoa deve usar a **própria** chave. Não compartilhe a sua.

---

## 2. Baixar a extensão

### 2.1. Baixar o arquivo

1. Abra a página da versão mais recente: <https://github.com/zurielamorim/revisa-ai-download/releases/latest>
2. Em **Assets**, clique no arquivo **`revisa-ai-X.Y.Z.zip`** (o número muda a cada versão).
   - Não use os arquivos "Source code": eles não têm a extensão.
3. O arquivo vai para a pasta **Downloads**.

### 2.2. Descompactar e guardar a pasta num lugar fixo

1. Dê dois cliques no `.zip` (no Windows: botão direito → **Extrair tudo**).
2. Vai aparecer uma pasta chamada **`revisa-ai`**.
3. **Mova essa pasta para um lugar onde ela vai ficar para sempre**, por exemplo
   `Documentos`.

> ⚠️ **Importante:** o Chrome usa a extensão **direto dessa pasta**. Se você apagar, mover ou
> renomear a pasta depois de instalar, a extensão para de funcionar e você perde a chave
> configurada. Não deixe a pasta na pasta Downloads se você costuma limpá-la.

Para conferir se está tudo certo, abra a pasta: você deve ver dentro dela um arquivo chamado
`manifest.json` e pastas como `background`, `content` e `icons`.

---

## 3. Instalar no Chrome

1. Abra o Chrome.
2. Na barra de endereço (onde você digita os sites), digite `chrome://extensions` e aperte
   **Enter**.
3. No **canto superior direito** da página, ligue a chave **Modo do desenvolvedor**.
4. Vão aparecer três botões novos no canto superior esquerdo. Clique em
   **Carregar sem compactação**.
5. Na janela que abrir, navegue até a pasta `revisa-ai` do passo 2.2, **entre nela** e
   clique em **Selecionar** (no Mac: **Selecionar**/**Abrir**).
   - A pasta certa é a que tem o `manifest.json` **diretamente dentro**. Se aparecer o erro
     *"Manifest file is missing or unreadable"*, você escolheu a pasta errada. Veja
     [Problemas comuns](#7-problemas-comuns).
6. O cartão **Revisa AI** aparece na lista de extensões. Pronto, está instalada.

### Deixar o ícone sempre visível

1. Na barra do Chrome, ao lado da barra de endereço, clique no ícone de **quebra-cabeça** 🧩.
2. Ache **Revisa AI** e clique no **alfinete** 📌 ao lado.
3. O ícone da extensão fica fixo na barra.

### Recarregar as abas já abertas

Se o Gmail, o Chat ou o WhatsApp Web já estavam abertos antes da instalação, **recarregue
essas abas** (tecla **F5**, ou **Cmd + R** no Mac). A extensão só entra nas páginas abertas
depois de instalada.

---

## 4. Criar e colar a chave da IA (API key)

A extensão não funciona sem uma chave. Escolha **um** dos dois provedores.

### Opção A: Google Gemini

1. Acesse <https://aistudio.google.com/apikey> e entre com sua conta Google.
2. Clique em **Create API key** (Criar chave de API).
3. Copie a chave que aparecer (um texto longo que começa com `AIza...`).

O Google costuma oferecer uma cota gratuita para testes. Os limites e preços mudam, então
confira na própria página do Google.

### Opção B: OpenAI

1. Acesse <https://platform.openai.com/api-keys> e entre (ou crie uma conta).
2. A OpenAI cobra por uso: é preciso cadastrar um meio de pagamento e colocar créditos em
   **Settings** → **Billing**.
3. Clique em **Create new secret key**, dê um nome (ex.: `Revisa AI`) e confirme.
4. Copie a chave (começa com `sk-...`). **Ela só é mostrada uma vez.** Se perder, crie outra.

### Colar a chave na extensão

1. Clique no ícone da extensão na barra do Chrome → **Configurações**.
   (Ou: botão direito no ícone → **Opções**.)
2. Em **Provedor**, marque **OpenAI** ou **Google Gemini**, o mesmo da chave que você criou.
3. Cole a chave no campo **API key** do provedor escolhido.
4. Deixe o campo **Modelo** como está. O padrão já é um modelo rápido e barato.
5. Clique em **Testar conexão**. Esse botão também salva as configurações.
6. Se aparecer **"Conexão OK — N erro(s) encontrado(s) na frase de teste"**, está tudo
   funcionando. Se aparecer um erro, veja [Problemas comuns](#7-problemas-comuns).

---

## 5. Usar no dia a dia

1. Escreva normalmente em qualquer campo de texto (e-mail, chat, formulário).
2. Quando você para de digitar por um instante (ou clica dentro de um texto já escrito), a
   extensão verifica o campo inteiro, começando pela parte perto do cursor.
3. Em um ou dois segundos aparecem os sublinhados:
   - **vermelho** = ortografia;
   - **azul** = gramática, concordância ou pontuação.
4. **Clique na palavra sublinhada** para abrir a sugestão:
   - clique na **sugestão em verde** para corrigir;
   - **Ignorar** esconde aquele erro até você recarregar a página;
   - **Reescrever mais natural** pede à IA uma versão melhor da frase inteira. Ela mostra
     uma prévia e só troca o texto se você clicar em **Aplicar**.
5. A tecla **Esc** fecha a sugestão.

### Corrigir ou melhorar um trecho inteiro

1. Selecione o texto que quer revisar (mais de uma palavra): arraste o mouse por cima ou
   aperte **Ctrl + A** (**Cmd + A** no Mac) para selecionar tudo.
2. Aparece uma barrinha logo abaixo da seleção com estes botões:
   - **Corrigir**: arruma só ortografia, acentos, gramática e pontuação, sem mudar suas
     palavras;
   - **Melhorar**: reescreve o trecho para ficar mais natural, mantendo o sentido e o tom.
   - **Tom**: reescreve a mensagem mudando o jeito de falar, sem mudar o sentido:
     **Amigável** (gentil e próximo), **Espontâneo** (leve, como numa conversa) ou **Formal**
     (profissional). Na prévia dá para trocar de tom antes de aplicar; cada troca é uma nova
     chamada à IA.
3. A extensão mostra o texto novo como prévia. Clique em **Aplicar** para trocar ou em
   **Cancelar** para deixar como está. **Esc** fecha a barra. **Ctrl + Z** desfaz depois de
   aplicar.
4. Se o trecho tiver links, imagens ou formatação (negrito, listas, a assinatura do Gmail), a
   prévia avisa: ao aplicar, tudo isso vira texto simples. Para não perder a assinatura,
   selecione só o corpo do e-mail em vez de usar Ctrl + A.

Cada seleção pode ter até 4000 caracteres.

### Ligar e desligar

Clique no ícone da extensão:

- **Ativo neste site** liga ou desliga a extensão só no site em que você está;
- o contador mostra quantas correções você aplicou desde que abriu o navegador.

Em **Configurações** dá para desligar a extensão inteira e montar listas de sites
**permitidos** ou **bloqueados**. Se a lista de permitidos não estiver vazia, a página **e**
cada quadro embutido nela precisam estar na lista. Exemplo: para o Chat dentro do Gmail,
permita `google.com` (vale para `mail.google.com` e `chat.google.com`).

### Faça um teste

Abra um e-mail novo no Gmail e digite:

```
Eu vai na escola amanha.
```

Em cerca de um segundo, `vai` deve ficar sublinhado em azul e `amanha` em vermelho.

---

## 6. Atualizar para uma versão nova

A extensão **não se atualiza sozinha**. Para saber se saiu versão nova, compare o número em
`chrome://extensions` com o da página <https://github.com/zurielamorim/revisa-ai-download/releases/latest>.

1. Baixe o `.zip` novo (passo 2.1) e descompacte.
2. Apague o conteúdo **de dentro** da sua pasta `revisa-ai` antiga e coloque no lugar o
   conteúdo da pasta nova. Mantenha a pasta **no mesmo lugar e com o mesmo nome**.
3. Abra `chrome://extensions` e clique na **seta circular** ↻ (Recarregar) no cartão da
   **Revisa AI**.
4. Recarregue as abas abertas (F5 / Cmd + R).

A chave e as configurações **não se perdem** ao atualizar desse jeito. Elas só se perdem se
você **remover** a extensão e instalar de novo.

A versão instalada aparece no cartão da extensão em `chrome://extensions`.

---

## 7. Problemas comuns

**"Manifest file is missing or unreadable" ao instalar**
Você escolheu a pasta errada. Às vezes o `.zip` cria uma pasta dentro da outra
(`revisa-ai/revisa-ai`). Escolha a pasta que tem o `manifest.json` diretamente
dentro.

**Nada fica sublinhado**
- Digite algo ou clique dentro do texto: a verificação só começa com uma ação sua.
- Recarregue a página (F5 / Cmd + R).
- Clique no ícone da extensão e confira se **Ativo neste site** está ligado.
- Em **Configurações**, clique em **Testar conexão**.
- Campos de senha, cartão, CPF e parecidos são ignorados de propósito.

**"Testar conexão" mostra erro**
- `HTTP 401` ou `403`: a chave está errada, foi apagada ou é de outro provedor. Confira se o
  provedor marcado é o mesmo da chave.
- `HTTP 429`: o limite de uso foi atingido ou acabaram os créditos. Na OpenAI, confira
  **Billing**. No Gemini, espere um pouco ou veja sua cota.
- `HTTP 404` mencionando o modelo: o nome no campo **Modelo** não existe. Volte para o padrão.

**A extensão sumiu ou parou de funcionar do nada**
A pasta foi movida, renomeada ou apagada. Coloque-a de volta no lugar ou instale de novo
(passo 3).

**O sublinhado aparece alguns pixels fora do lugar**
Pode acontecer em sites com fontes incomuns. A correção ao clicar continua funcionando.

---

## 8. Privacidade

- O texto que você digita é enviado **só** para o provedor escolhido (OpenAI ou Google), e
  só quando a extensão está ligada naquele site, há uma chave configurada e você acabou de
  digitar ou clicar no campo, com limite de chamadas por minuto.
- Campos identificados como senha, cartão, CPF, token ou código de verificação são ignorados
  (pelo tipo do campo e por nome, rótulo ou dica do campo). A detecção é por pistas: um campo
  sem nenhuma pista pode passar. Números puros (cartão, CPF, códigos só com dígitos) nunca são
  enviados.
- Para não gastar sua cota por acidente, há um limite de 60 verificações por minuto por aba
  (120 no total).
- O texto não é gravado no computador. O que já foi verificado fica só na memória da aba e
  some ao recarregar.
- A chave fica salva só no seu Chrome (`chrome.storage.local`) e só é usada pela parte interna
  da extensão. As páginas que você visita não têm acesso a ela, e mensagens de erro da IA não
  são mostradas dentro das páginas.

---

## 9. Download oficial e licença

- O **único** lugar oficial para baixar a Revisa AI é a página
  <https://github.com/zurielamorim/revisa-ai-download/releases/latest>. Não instale cópias enviadas por outras pessoas ou baixadas de outros sites: uma
  versão alterada poderia roubar a sua chave de API.
- Cada versão traz nas notas o código **SHA-256** do arquivo. Quem quiser conferir pode
  comparar com o resultado de `shasum -a 256 revisa-ai-X.Y.Z.zip` (Mac/Linux) ou
  `Get-FileHash revisa-ai-X.Y.Z.zip` (Windows PowerShell).
- Uso pessoal permitido. Redistribuir ou modificar não é permitido. Veja o arquivo
  [LICENSE](LICENSE).
