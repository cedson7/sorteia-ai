# Sorteia Aí

Ferramenta recreativa de sorteio: nomes, números, roleta, times equilibrados
(com cabeças de chave), amigo secreto com link individual, bingo, dados e
cara ou coroa. Sem cadastro, sem prêmios, sem apostas e sem dinheiro no app.

Esta página é a versão web do Sorteia Aí e também a página de revelação do
amigo secreto: cada participante recebe um link próprio e só ele vê quem tirou.

## Privacidade

- O sorteio acontece no aparelho de quem organiza. Não há servidor do app,
  conta nem banco de dados.
- No link secreto, o par (quem recebe e quem foi tirado) viaja no fragmento
  da URL (a parte depois do `#`). Por regra dos navegadores, o fragmento
  **não é enviado ao servidor** que hospeda esta página: ele só existe no
  aparelho de quem abre o link.
- Cada link contém somente o par daquela pessoa, com um código de
  conferência que detecta link alterado ou incompleto.
- Listas salvas e histórico ficam no aparelho (localStorage), nunca aqui.

## Uso

Abra a página, escolha um modo e sorteie. Para o amigo secreto, o organizador
monta a lista, define quem não pode se tirar (casal, família) e envia o link
secreto de cada participante, um por um.
