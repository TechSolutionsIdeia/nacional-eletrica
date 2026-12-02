# LP Nacional Materiais Elétricos (completa + Clube do Eletricista) · 30/10/2026

Substitui a v1 `lp-clube-eletricista-20261030`, que falava só do clube.

**Conversão:** tudo cai no WhatsApp **(44) 99128-1989**, com uma mensagem pronta diferente para cada botão. Assim a loja sabe de onde veio cada contato: categoria de produto, showroom, clube ou contato geral.

## Estrutura
1. **Hero "Campo Mourão liga na Nacional."**: skyline da cidade à noite com as janelas acendendo, uma faísca correndo pelo fio dos postes até a fachada da Nacional, as coordenadas da cidade e a torre de igreja estilizada. Tem 2 CTAs: orçamento e "Sou eletricista → Clube".
2. Faixa amarela: 2 lojas · faz entrega · recicla lâmpadas · orçamento no WhatsApp
3. **8 categorias** de produto, cada uma com botão de orçamento já preenchido
4. **Showroom de iluminação** da Loja 2
5. Marcas parceiras
6. **Clube do Eletricista**: o benefício em destaque é a *lista de ofertas toda semana no WhatsApp*. Depois vêm mais 3 benefícios e o formulário de cadastro.
7. Lojas (foto + "Como chegar"), FAQ e CTA final

## ⚠ CONFIRMAR COM A LOJA
- **Clube:** confirmar a "condição de profissional", se é grátis e se exige CNPJ (benefícios 2–4 e FAQ). A lista semanal de ofertas foi confirmada pelo Tales.
- **Entrega e reciclagem de lâmpadas:** vieram dos atributos do Perfil no Google (ago/2026). Confirmar.
- **Categorias:** são o mix típico de uma loja de material elétrico. Tirar o que eles não vendem.
- **Horário da Loja 2.**
- **Coordenadas no hero:** valor aproximado do centro de Campo Mourão.

## Anúncio
Divulgar com UTM: `?utm_source=meta&utm_medium=cpc&utm_campaign=nacional-site`, ou `campaign=clube-eletricista` para campanhas voltadas aos eletricistas, apontando para `#clube`.

## Publicação (só quando pedir)
Hospedagem da Idéia, Netlify Drop ou uma subpasta do WordPress deles.

## Eletricista do Clube (31/10): imagens geradas por I.A (Magnific Mystic)
- A página usa `img/eletricista-real.jpg` por padrão. Com `index.html?versao=caricatura`, ela troca para `img/eletricista-caricatura.jpg`.
- Para deixar uma versão fixa, troque o `src` de `#foto-eletricista`.
- Originais (2 de cada estilo) em `img/ia/`: real-1, real-2, caricatura-1 e caricatura-2. Na LP estão a real-2 e a caricatura-1, que têm o texto do cartão mais limpo.
- São pessoas fictícias, não clientes da loja. Se quiserem uma foto com um eletricista real do clube, troque o arquivo e mantenha o enquadramento 4:5.

## Rodada 31/10
- **Verde no hero:** brilho de aurora verde, uma 2ª faísca verde no fio, 1/3 das janelas verdes, o "NACIONAL." em degradê amarelo→verde e a linha do chão em verde/amarelo.
- **Cards de produto:** o ícone se abre num círculo e vira a foto do produto quando o card entra na tela (IntersectionObserver), com um card depois do outro. As fotos estão em `img/produtos/` (geradas por I.A, fundo índigo, sem marca). Os originais estão em `img/ia/produtos/`.
- **Fotos REAIS da Loja 2** (achadas no PC, as mesmas do Perfil no Google): fachada `Downloads\IMG_1604.HEIC` → `img/loja2-fachada.jpg` (card da Loja 2) e interior `Downloads\loja 2 nac.jpeg` → `img/loja2-interior.jpg` (seção showroom). As duas fundem no fundo com degradê (mask-image).
- **Loja 1:** só existe a foto da fachada (print do Google). Não achei foto interna no PC.
- **Caricatura v2:** logo OFICIAL aplicada em perspectiva no cartão (com "CLUBE DO ELETRICISTA") e no adesivo do capacete, com detalhes verdes (gola, bolsos, faixa do capacete). Script: `aplicar_logo.py` no scratchpad da sessão. Base em `img/ia/caricatura-v2-1.jpg`, resultado em `img/ia/caricatura-v2-1-logo.jpg`.
- `caricatura.html` = mesma página com a caricatura no clube (gerada a partir do index.html).
- Preview local: config `nacional-lp` (porta 4330) no launch.json de motions.

## Hero institucional (31/10)
Pedido do Tales: "algo mais institucional, só da logo no hero". A skyline animada saiu.
- Barra índigo fina no topo com "Campo Mourão · PR", o menu (no desktop) e o telefone. A logo saiu do topo para não aparecer duas vezes.
- Hero branco com grade suave e um brilho amarelo/verde atrás. No centro, a **logo oficial grande** (`img/logo-grande.webp`, 1200px, a partir de `Downloads\nacional-me.png`) com 3 efeitos discretos: entrada suave, um brilho que atravessa a logo uma vez e um raio verde que sai da ponta da seta.
- Embaixo: o slogan "Iluminando o seu caminho!", uma linha de apoio, os 2 botões e listras verde/índigo antes da faixa amarela.

## Fotos reais do Perfil no Google (31/10)
Baixadas das fotos públicas da matriz no Maps, com autorização do Tales. Originais (2400px) em `img/gmn/original/gmn-01..11.jpg` e folha de contato em `img/gmn/_folha.jpg`.
- **Card da Loja 1:** `gmn/loja1-fachada.jpg`, a fachada em alta resolução (substitui o print antigo).
- **Cards com produto real:** Tomadas (torre multiplug), Iluminação (Taschibra), Chuveiros (Lorenzetti), Ferramentas (painel INGCO), além de 2 cards novos: **Câmeras e segurança** (Intelbras) e **Extensões e enroladores** (Durin). Fios, Quadros, Motores e Eletrodutos continuam com imagem de I.A, porque não há foto real.
- **Faixa "Por dentro"** abaixo das lojas: balcão com a logo, corredor e prateleira Intelbras. No celular desliza para o lado; no desktop mostra as 3 lado a lado.
- **"Como chegar"** agora abre direto o perfil de cada loja no Maps: Loja 1 `maps.google.com/?cid=2268328097993201257` e Loja 2 `maps.google.com/?cid=7699122966352016743`.
- ⚠ Confirmar que essas fotos foram enviadas pela própria Nacional (e não por clientes) antes de publicar o site.

## Ajustes 01/11
- Faixa "Por dentro" **sem legendas** nas fotos.
- Cards de produto **sem "Pedir orçamento →"**. O card inteiro continua clicável e abre o WhatsApp com a mensagem daquele produto.
- **Clube sem formulário:** agora é só o botão "Quero entrar no clube". ⚠ Colar o link do grupo/comunidade do clube na variável `CLUBE_LINK` (no `<script>` do index.html, e gerar o caricatura.html de novo). Enquanto estiver vazia, o botão abre o WhatsApp da loja com "Quero entrar no Clube do Eletricista…".
- **Perguntas frequentes removidas** (pedido do Tales, 01/11). A página vai das lojas direto para a chamada final. Com isso saíram também as afirmações não confirmadas sobre entrega, CNPJ e reciclagem.

## Caricatura dentro da loja (02/12)
- **caricatura.html** (e `index.html?versao=caricatura`) agora usa `img/eletricista-caricatura-loja.jpg`: o boneco recortado (BiRefNet local) e montado na **foto real do balcão da Loja 1** (`gmn-05`), com a logo e o 'iluminando seu caminho' na parede atrás. A montagem tem fundo levemente desfocado, sombra no piso e luz ajustada. Versão grande em `img/ia/caricatura-na-loja-full.jpg`.
- O recorte do boneco (PNG transparente) fica em `img/ia/caricatura-v2-1-logo-recorte.png` e serve para posts e outras artes.

- **02/12: a caricatura dentro da loja é a versão FIXA da LP** (pedido do Tales). `index.html` usa `img/eletricista-caricatura-loja.jpg`, e o parâmetro `?versao=` saiu. `caricatura.html` ficou igual ao index. A foto do eletricista real (`img/eletricista-real.jpg`) continua na pasta, sem uso.
