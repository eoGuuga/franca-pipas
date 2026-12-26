# França Pipas

Vitrine de uma loja de pipas em Francisco Morato, São Paulo, que vende no varejo e no atacado. A pessoa escolhe os produtos no celular, e o pedido chega escrito no WhatsApp da loja.

[Abrir o site](https://eoguuga.github.io/franca-pipas/)

*A storefront for a kite shop. People choose the products on their phone, and the order arrives written in the shop's WhatsApp. Plain HTML, CSS and JavaScript.*

## Como funciona

- Uma página só, em HTML, CSS e JavaScript puro. Não tem servidor, instalação nem dependência.
- Os produtos ficam numa lista dentro do `index.html`. Nome, preço, foto e estoque se mudam ali.
- O filtro de categoria vai no endereço, então a loja manda o link já aberto em carretilha ou em linha.
- O carrinho vive só na memória da página. Nada de quem compra fica guardado.

## O que deu trabalho

**O pedido inteiro viaja dentro do link do WhatsApp.** Quanto mais itens, maior o endereço. Medi com o catálogo de verdade: perto de 20 itens ele passa de 2.000 caracteres, e daí em diante um navegador antigo pode cortar o fim do pedido. O que mais pesa é o tamanho do nome do produto.

**Pipa não aceita recorte automático de fundo.** A vareta é tão fina que o recorte a trata como sujeira, e a pipa sai parecendo quebrada. Voltei 42 fotos para o original.

As outras medidas e decisões estão em [NOTAS.md](NOTAS.md).

## Rodar

Abra o `index.html` no navegador.
