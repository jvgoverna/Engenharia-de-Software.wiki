# Modelo de Domínio
![Modelo de Domínio](https://github.com/jvgoverna/Engenharia-de-Software/blob/main/Captura%20de%20tela%202024-05-17%20183106.png)


# Dicionário de Dados

## 1 - Classe Cliente:
<ul>
<li> Descrição dos dados: Atributos utilizados para realização do cadastro no aplicativo.
<li> Descrição dos relacionamentos: O cliente deve adquirir uma receita médica para realizar a compra do produto, assim como ele deve efetuar  a compra para adquiri-lo.
</ul>

## 2 - Classe Receita Médica:
<ul>
<li> Descrição dos dados: Atributos prescritos na receita médica.
<li> Descrição dos relacionamentos: O cliente requere uma receita médica, para assim ser validada pelo nutricionista e permitir a aquisição dos suplementos através do pagamento.
</ul>

## 3 - Classe Nutricionista:
<ul>
<li> Descrição dos dados: Atributos necessários para comprovar a veracidade do nutricionista.
<li> Descrição dos relacionamentos: O nutricionista analisa a receita médica.
</ul>

## 4- Classe Compra:
<ul>
<li> Descrição dos dados: Atributos necessários para a realização da compra pelo cliente.
<li> Descrição dos relacionamentos: O cliente compra os suplementos que estão presentes na receita médica. A compra é intermediada pelo pagamento.
</ul>

## 5- Classe Pagamento:
<ul>
<li> Descrição dos dados: Atributos gerados para evidenciar a compra dos suplementos.
<li> Descrição dos relacionamentos: O pagamento emiti dados de comprovação da compra.
</ul>
