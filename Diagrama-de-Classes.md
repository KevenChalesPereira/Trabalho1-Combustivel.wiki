```mermaid
classDiagram
namespace Trabalho1{
    class Program {
        - carro: Carro
        - calculo: Calc
        - home: int
       
        + Main(args: string[]): void
    }
    class Carro {
        - tipo_car: string 
        - con_eta: double
        - con_gas: double
        
        + editar_dados(gas: double, eta: double): void
    }
    class Calc {
        + calcular(gas: double, eta: double, v_gas: double, v_eta: double): string
    }
 }
```
# Pacotes
## Trabalho1: agrupa todas classes do projeto.
# Classes
## Program
Classe padrão dos sistemas, responsável pela inicialização do sistema
### Métodos
+Main(args: string[]) : : void
método que inicia o sistema, precede todos outros métodos.
## Carro
Classe que armazena os dados de consumo de um carro.
### Métodos
+editar_dados(gas: double, eta: double) : : void
método responsável por receber e atualizar os valores de consumo.
Entradas: 
- gas: double, valor de consumo da gasolina.
- eta: double, valor de consumo de etanol.
Retorno:
- este método não possui retorno.
## Calc
Classe que contem os cálculos feitos pelo sistema.
### Métodos
+calcular(gas: double, eta: double, v_gas: double, v_eta: double) : : string
Método que recebe os valores e faz a conta do melhor combustível.
Entradas:
- gas: double, valor de consumo da gasolina.
- eta: double, valor de consumo de etanol.
- v_gas: double, valor em R$(reais) da gasolina.
- v_eta: double, valor em R$(reais) do etanol.
Retorno:
- Uma resposta em string que informa qual a melhor opção.

