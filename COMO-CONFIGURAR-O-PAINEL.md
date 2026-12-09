# Painel da Pogili: como colocar no ar

Você só faz isso uma vez. Leva uns 15 minutos.

## 1. Criar o banco no Supabase

1. Entre em supabase.com e crie um projeto novo (o plano grátis basta). Em **Region**, escolha **South America (São Paulo)**.
2. Abra o arquivo **pogili-banco.sql**. No final dele, troque `seu-email@exemplo.com` pelo e-mail que você vai usar para entrar no painel.
3. No Supabase, vá em **SQL Editor → New query**, cole o arquivo inteiro e clique em **Run**.
   - Isso cria as tabelas, as regras de segurança, a pasta de fotos e o cardápio de hoje.
   - Pode rodar de novo sem medo: ele não duplica nada.

## 2. Ajustar o login

Em **Authentication → URL Configuration**:

- **Site URL**: o endereço do site (ex.: `https://pogili.onrender.com`).
- **Redirect URLs**: adicione `https://pogili.onrender.com/admin.html` (com o endereço certo).

Sem isso, os links de "confirmar e-mail" e "esqueci a senha" não voltam para o painel.

## 3. Ligar o site ao banco

1. No Supabase, vá em **Project Settings → API Keys**.
2. Copie a **Project URL** e a **Publishable key** (começa com `sb_publishable_`).
3. Cole as duas no arquivo **config-supabase.js**:

```js
window.POGILI_SUPABASE = {
  url: "https://SEU-PROJETO.supabase.co",
  chave: "sb_publishable_..."
};
```

Nunca use a chave **secret** / **service_role** aqui.

## 4. Publicar

Suba no GitHub todos os arquivos do zip (incluindo `admin.html` e `config-supabase.js`). O Render publica sozinho.

## 5. Primeiro acesso

1. Abra `https://SEU-SITE/admin.html`.
2. Toque em **Primeiro acesso**, use o e-mail que você colocou no SQL e crie sua senha.
3. Confirme pelo link que chega no e-mail e entre.

## 6. Liberar a Pogili

No painel, aba **Equipe → Adicionar pessoa**, coloque o e-mail de quem vai cuidar do site.
Essa pessoa abre o painel, toca em **Primeiro acesso** e cria a própria senha.

- **Administradora**: mexe em tudo e gerencia a equipe.
- **Equipe**: mexe no cardápio, combos, destaques, horário e avisos.

Tirar alguém da equipe bloqueia o acesso na hora.

## O que o painel muda no site

| Aba | O que muda |
|---|---|
| Cardápio | Categorias, itens, ingredientes, preços, promoção (preço riscado), fotos, mostrar/esconder |
| Combos | Combos, o destaque grande vermelho, etiquetas e fotos |
| Destaques do topo | As pizzas que giram no topo, com o selo de preço |
| Horário | Horário da semana ("Aberto agora" / "Fechado") |
| Avisos | Faixa no topo do site, com data para começar e terminar; tipo "Fechado" deixa o site como fechado |

## Bom saber

- Se o Supabase estiver fora do ar ou não configurado, o site continua funcionando com o conteúdo que já está escrito no `index.html`.
- O iFood não se conecta ao site: mudou preço num, mude no outro.
- No plano grátis, o Supabase pode pausar um projeto que fica muito tempo sem uso. Se acontecer, entre no Supabase e clique em **Restore**.
