# GASTOS DO CARTÃO – JORGE GONZAGA

## 1. Sobre o Projeto

O sistema **Gastos do Cartão – Jorge Gonzaga** foi desenvolvido para facilitar o controle e o acompanhamento das despesas realizadas com cartão de crédito por meio de mensagens SMS recebidas do banco.

A aplicação permite registrar compras, visualizar os gastos por mês, calcular automaticamente o total das despesas e gerar extratos em PDF.

## 2. Funcionalidades

- **Cadastro de gastos:** permite adicionar compras copiando e colando mensagens SMS do cartão.
- **Identificação automática:** identifica o valor e a data das compras aprovadas.
- **Organização mensal:** permite visualizar os gastos de um mês específico ou de todos os meses.
- **Cálculo automático:** soma os valores das compras e apresenta o total gasto.
- **Remoção de registros:** permite excluir gastos individualmente ou limpar os registros do período selecionado.
- **Geração de PDF:** permite baixar o extrato de gastos em formato PDF.
- **Compartilhamento pelo WhatsApp:** abre uma conversa no WhatsApp com o resumo do extrato.
- **Armazenamento local:** utiliza o LocalStorage do navegador para salvar os registros, mantendo os dados mesmo após fechar a página.

## 3. Tecnologias Utilizadas

- HTML5 – Estrutura da aplicação.
- CSS3 – Estilização e organização visual.
- JavaScript – Funcionalidades, processamento das mensagens e cálculos.
- LocalStorage – Armazenamento dos registros no navegador.
- API de links do WhatsApp – Abertura da conversa para compartilhamento do resumo.

## 4. Estrutura dos Arquivos

O projeto possui a seguinte estrutura:

```text
GASTOS-DO-CARTAO/
│
├── index.html
├── style.css
└── README.md
```

## 5. Como Executar o Sistema

1. Baixe ou extraia os arquivos do projeto.
2. Localize a pasta onde os arquivos estão salvos.
3. Abra o arquivo `index.html` em um navegador, como Google Chrome ou Microsoft Edge.
4. O sistema será carregado e estará pronto para utilização.

Não é necessário instalar banco de dados ou realizar configurações adicionais.

## 6. Como Utilizar

1. Copie a mensagem SMS recebida sobre uma compra aprovada.
2. Cole a mensagem no campo indicado na tela inicial.
3. Clique no botão **Adicionar**.
4. Selecione o mês desejado para consultar os gastos.
5. Confira a lista de compras e o total gasto.
6. Utilize a opção **Baixar extrato (PDF)** para gerar o documento.
7. Utilize a opção **Enviar por WhatsApp** para compartilhar o resumo do extrato.

## 7. Armazenamento dos Dados

Os registros são armazenados no LocalStorage do navegador utilizado. Dessa forma, os gastos permanecem salvos no mesmo navegador e dispositivo, mesmo após fechar a aplicação.

**Observação:** os dados não são armazenados em um servidor ou banco de dados externo. A limpeza dos dados do navegador pode ocasionar a perda dos registros.

## 8. Considerações Finais

O sistema foi desenvolvido com o objetivo de proporcionar praticidade, organização e facilidade no controle das despesas realizadas com cartão de crédito, oferecendo uma interface simples e recursos para consulta e geração de extratos.
