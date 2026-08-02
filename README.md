# ECR-R — página para GitHub Pages

Projeto estático para publicar no GitHub Pages, com armazenamento das respostas em uma planilha Google por meio de um backend no Google Apps Script.

## O que o projeto faz

- mostra 36 afirmações, uma por vez;
- embaralha a ordem visual, preservando a numeração para correção;
- usa uma escala de 1 a 7;
- exige consentimento explícito;
- funciona em celular e computador;
- calcula ansiedade e evitação no backend;
- grava pontuações e respostas brutas em uma planilha Google;
- não mostra uma classificação automática ao participante;
- evita envios duplicados causados por duplo clique ou recarregamento;
- não usa cookies, publicidade ou rastreadores externos.

## Limitação acadêmica importante

A redação em português presente neste projeto é uma tradução funcional própria, dirigida à parceira atual. Ela preserva os 36 itens e a estrutura do ECR-R original, mas **não deve ser apresentada como uma versão brasileira validada do instrumento completo**.

A adaptação brasileira publicada e validada encontrada na literatura é uma versão reduzida de 12 itens. Em pesquisa acadêmica formal ou avaliação psicológica profissional, utilize a versão autorizada e validada adequada ao objetivo.

Este formulário não diagnostica transtornos, não determina culpa pela crise e não decide se o relacionamento deve continuar.

---

# 1. Publicar o backend no Google Apps Script

1. Entre em `https://script.google.com`.
2. Crie um novo projeto.
3. Apague o conteúdo de `Code.gs` e cole o arquivo `backend/Code.gs`.
4. Em **Configurações do projeto**, habilite a exibição do manifesto.
5. Substitua o conteúdo de `appsscript.json` pelo arquivo `backend/appsscript.json`.
6. No seletor de funções, escolha `setup` e clique em **Executar**.
7. Autorize o script.
8. Abra o registro da execução. Ele exibirá a URL da planilha criada.
9. Clique em **Implantar → Nova implantação**.
10. Selecione **Aplicativo da Web**.
11. Configure:
    - Executar como: **você**;
    - Quem pode acessar: **qualquer pessoa**.
12. Implante e copie a URL terminada em `/exec`.

## Teste do backend

Abra a URL `/exec` no navegador. A mensagem **“Coletor ativo”** deve aparecer.

---

# 2. Conectar o site ao backend

Abra `config.js` e substitua:

```js
BACKEND_URL: "COLE_AQUI_A_URL_DO_APPS_SCRIPT_TERMINADA_EM_EXEC"
```

pela URL copiada, preservando as aspas.

O token já foi configurado nos dois lados:

```text
NMO6-FQO6-MLP7-CF9S
```

Ele evita envios acidentais por outro formulário, mas não deve ser tratado como segredo, porque todo código de um site estático pode ser visualizado pelo navegador.

---

# 3. Criar o repositório no GitHub

Nome sugerido:

```text
aulas
```

Coloque na raiz do repositório:

- `index.html`
- `config.js`
- `.nojekyll`
- a pasta `assets`
- opcionalmente a pasta `backend` e este `README.md`

A pasta `backend` não é executada pelo GitHub Pages; ela serve apenas como cópia do código do Apps Script.

---

# 4. Ativar o GitHub Pages

No repositório:

1. Abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Escolha:
   - Branch: `main`;
   - Pasta: `/ (root)`.
4. Salve.

Para o usuário `jyrikes` e um repositório chamado `aulas`, o endereço esperado é:

```text
https://jyrikes.github.io/aulas/
```

O arquivo `.nojekyll` faz o GitHub Pages servir os arquivos estáticos diretamente.

---

# 5. Onde ver as respostas

A função `setup()` cria no seu Google Drive a planilha:

```text
Respostas ECR-R — Parceira atual
```

A aba **Respostas** contém:

- data e hora;
- ID da resposta;
- nome ou código;
- ansiedade;
- evitação;
- tempo de preenchimento;
- Q01 a Q36.

A aba **Dicionário** mostra a dimensão, os itens invertidos e o texto de cada afirmação.

## Correção aplicada

- Ansiedade: itens 1 a 18; inversão dos itens 9 e 11.
- Evitação: itens 19 a 36; inversão dos itens 20, 22, 26–31 e 33–36.
- Cada resultado é a média dos 18 itens, variando de 1 a 7.
- Não há ponto de corte universal nem classificação obrigatória em quatro estilos.

---

# Privacidade

- Informe claramente ao participante que você terá acesso às respostas.
- Não compartilhe a planilha publicamente.
- Use iniciais ou um código quando o nome completo não for necessário.
- Exclua os dados quando deixarem de ser necessários.
- Para interromper novos envios, encerre a implantação do Apps Script ou altere o token nos dois arquivos e publique novamente.

# Referência original

Fraley, R. C., Waller, N. G., & Brennan, K. A. (2000). *An item response theory analysis of self-report measures of adult attachment*. Journal of Personality and Social Psychology, 78(2), 350–365. https://doi.org/10.1037/0022-3514.78.2.350


## Publicação atual

Este projeto foi enviado ao repositório `jyrikes/aulas`. A URL planejada é `https://jyrikes.github.io/aulas/`.
