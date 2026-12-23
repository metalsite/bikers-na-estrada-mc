# BIKERS NA ESTRADA M.C - RJ — site (exercício)

Site de uma página do motoclube **BIKERS NA ESTRADA M.C - RJ** (Rio de Janeiro, Brasil).

- **Lema:** “Um bom motociclista se faz na estrada”
- **Frase:** “Não importa a cilindrada, o importante é andar de moto e ser feliz”
- **Presidente e Fundador:** Deadpool
- **Pilares:** Respeito, Igualdade, Honra e Irmandade
- **Instagram oficial:** [@bikersnaestrada22](https://www.instagram.com/bikersnaestrada22)

## Sobre este repositório

Este repositório é um **exercício** e deve ficar **privado, sem link público**:

- **Não ativar o GitHub Pages** — não é para gerar endereço público do site.
- Serve como guarda/backup do código e treino de edição.
- Onde falta informação real (diretoria além do presidente, WhatsApp, e-mail, datas de rolê, fotos), o site mostra **[EDITAR]** — nenhum endereço, telefone, CNPJ ou nome foi inventado.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O site inteiro em um arquivo só (visual e comportamento dentro dele). É só abrir no navegador ou no celular. |
| `README.md` | Este guia. |

## Como editar (linguagem simples)

Abra o `index.html` em qualquer editor de texto. Dentro dele há comentários com **EDITAR** marcando cada lugar. Depois de salvar, abra o arquivo no navegador para conferir.

### Trocar um texto
Procure o texto na página (Ctrl+F) e escreva o novo por cima. Exemplo: a história do clube fica na seção **Sobre o Clube**; o lema fica no topo (hero) e no rodapé.

### Trocar uma foto
Hoje os espaços de foto são blocos desenhados (estrada/comboio), sem foto externa inventada. Para usar foto real:

1. Coloque o arquivo da foto na mesma pasta do `index.html` (ex.: `comboio.jpg`).
2. No bloco marcado `EDITAR FOTO` ou `EDITAR FOTOS DA GALERIA`, troque o bloco por:

```html
<figure class="gal-item">
  <img src="comboio.jpg" alt="Comboio do clube na estrada">
  <figcaption>Legenda da foto</figcaption>
</figure>
```

### Cadastrar / trocar a data de um rolê
Na seção **Agenda / Próximos Rolês**, cada rolê é um card. Troque `[EDITAR — data]`, destino, ponto de encontro e horário de saída. Para adicionar outro rolê, copie um card inteiro e cole abaixo, mudando os dados. Notícias e avisos funcionam do mesmo jeito, na seção **Notícias**.

### Colocar o WhatsApp e o e-mail do clube
No fim do `index.html`, no trecho marcado **EDITAR CONTATOS AQUI**, preencha:

```js
var EMAIL_DO_CLUBE = "email-do-clube@exemplo.com";
var WHATSAPP_DO_CLUBE = "5521999999999"; // DDI + DDD + número, só dígitos
```

Com isso, o botão de WhatsApp e o formulário de contato / “Quero Rodar Junto” passam a funcionar de verdade. Enquanto estiverem vazios, o site mostra **[EDITAR]** e orienta o visitante a falar pelo Instagram.

### Trocar nomes da diretoria
Na seção **Diretoria**, troque cada `[EDITAR]` (Vice-Presidente, Diretor de Disciplina, Secretário e Tesoureiro) pelo nome/apelido real. O Presidente e Fundador **Deadpool** já está em destaque.

## Aviso importante: painel administrativo x GitHub

A versão completa do site com **área administrativa (/admin)** — login, edição sem código, mensagens recebidas e backup — **não roda no GitHub Pages**, porque o GitHub Pages só hospeda página estática (sem servidor/banco de dados).

- **Aqui neste repositório:** fica a versão estática (este `index.html`), como exercício/backup privado, sem link.
- **Versão com /admin funcionando:** é a versão entregue separadamente, fora do GitHub. É nela que as edições pelo painel aparecem no site na hora.

Se um dia o clube quiser publicar de verdade, o caminho é: decidir a conta/repositório, preencher os campos [EDITAR] com dados reais e fotos do clube, e só então ativar a publicação — ou hospedar a versão com painel em um serviço que rode servidor.

---

© BIKERS NA ESTRADA M.C - RJ · Todos os direitos reservados.
Respeito · Igualdade · Honra · Irmandade
