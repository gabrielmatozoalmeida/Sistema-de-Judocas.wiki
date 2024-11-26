# 2. Restrições

## 2.1 Restrições de Equipe e Processo de Desenvolvimento
Uma restrição é o fato de a equipe ser formada por apenas dois desenvolvedores, que ficaram responsáveis tanto pela parte de projeto do sistema, quanto pela administração do banco de dados e pela implementação do sistema.

## 2.2 Restrições Ambientais e de Tecnologia
Pelo fato de a Federação não poder bancar os custos da compra de ambientes integrados para desenvolvimento e sistemas de gerenciamento de banco de dados proprietários, a implementação do sistema proposto deverá ser baseada em software livre.

## 2.3 Restrições de Entrega e Implantação
Deve-se preferencialmente optar pela utilização de um SGBD embarcado, evitando assim que o usuário tenha necessidade de instalar e configurar o mesmo além da própria instalação da aplicação.

# 3. Riscos

## 3.1 Riscos Tecnológicos
O principal risco é a migração de dados, sujeita a conflitos de generalização (quando um atributo ou classe assume valor de muitos atributos ou representa várias classes em outro banco de dados) e conflitos de tipos de dados (um tipo de dado difere de outro tipo de dado do atributo com mesmo significado em outro banco de dados). A aplicação atual é totalmente baseada no Microsoft Access, que é uma tecnologia proprietária. O Sistema proposto deverá utilizar um Sistema Gerenciador de Banco de Dados (SGBD) livre que melhor se adeque ao problema. As adaptações podem representar também riscos no que diz respeito ao prazo de entrega.

## 3.2 Riscos de Habilidades e Recursos
Apesar do time de desenvolvedores ter familiaridade com Java, existe o fato de não terem antes executado migração de dados de tabelas não normalizadas.
