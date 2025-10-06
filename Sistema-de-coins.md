# Sistema de Coins

🔗 **Aqui você irá encontrar todas as exports disponíveis no sistema de coins!**

### wortexCoins

```lua 
--Atualizar os coins do player
exports['wortexCoins']:atualizarCoins ( player ) -- (Server-Side) [ player = elemento do player ] { Não há retorno. }

-- Setar coins para uma conta
exports['wortexCoins']:setarCoins ( conta, coins ) -- (Server-Side) [ conta = nome da conta a ser setado o coins ] [ coins = valor numerico de coins que serão setados] { Não há retorno. }

-- Pegar coins de uma conta
exports['wortexCoins']:getCoins ( conta ) -- (Server-Side) [ conta = nome da conta a ser setado o coins ] { Retorna a quantidade de coins (Numérico) }

-- Setar coins para uma conta
exports['wortexCoins']:removerCoins ( conta, coins ) -- (Server-Side) [ conta = nome da conta a ser retirado os coins ] [ coins = valor numerico de coins que serão retirados] { Não há retorno. }

```
