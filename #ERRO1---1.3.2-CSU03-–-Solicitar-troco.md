# 1.3.2 CSU03 – Solicitar troco 

![](https://raw.githubusercontent.com/shawnkawabe/Source-Code-Inspection/master/images/Captura%20de%20tela%202023-03-31%20204808.png)


# Fluxo principal

Ação do ator | Ações do sistema
---------------------------          | ---------------------------
(1)O Cliente solicita devolução do saldo restante como troco. | ---------------------------
---------------------------   | (2) O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papelmoeda.
---------------------------   | (3) O Sistema zera o valor do saldo.
---------------------------   | (4) O sistema informa o saldo atual. Caso de Uso é encerrado.


# Fluxo Alternativo

Ação do ator | Ações do sistema
---------------------------          | ---------------------------
(1)O Cliente solicita devolução do saldo restante como troco. | ---------------------------
---------------------------   | (2) O Sistema fala que não tem saldo suficiente para solicitação de troco.
