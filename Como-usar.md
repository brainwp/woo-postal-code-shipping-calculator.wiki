Antes de iniciarmos: Você sabe o que é JSON? Se não souber, por favor leia sobre isso:
http://www.devmedia.com.br/introducao-ao-formato-json/25275

Para adicionar postcodes você vai até o dashboard (wp-admin) -> WooCommerce -> Configurações -> Entrega

Na página Entrega você vai até a seção Metodo de entrega e clica em WooCommerce JSON Postcode Shipping, primeiro precisamos ativar esse metodo de entrega, para isso é só clicar no checkbox de Habilitar.

Depois, vá até a área de texto e comece a editar seus postcodes!

### Sintaxe:

{
"Código": "Preço"
}

### Exemplo funcionais:

{
"12910-610": "50",
}
Esse exemplo vai cobrar o preço 50R$ (ou qualquer outra moeda que estiver usando) para o CEP 12910-610:

Um exemplo com três postcodes:
{
"12910-610": "50",
"12910-640": "60",
"12910-680": "67",
}

Nós podemos usar o caractere `*` para colocar um postcode valido para mais de uma area, por exemplo:

{
"12910*":"50"
}

Esse exemplo vai fazer todos postcodes que comecem com 12910 terem o preço de 50. Por exemplo, se meu postcode é 12910-610, o preço dele vai ser 50, assim como se eu tiver o postcode 12910-650.