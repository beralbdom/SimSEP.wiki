### 1. Arquivo de entrada
O simulador toma como entrada um arquivo .txt denominado `Dados_Iniciais.txt` com informações do sistema a ser analisado.

### 2. Formatação do arquivo de entrada
O arquivo de entrada deve conter a _quantidade de barras do sistema_, o _step_ do perfil de carga (em segundos) e o _tipo de carga por barra_. Para um exemplo de um sistema com 5 barras, define-se o número de barras do sistema e o step na linha 2. A partir da linha 6, deve-se definir o tipo de carga para cada barra (de 1 a 5), de modo que a linha imediatamente após a última carga seja `default      Comercial`.

```
Qt. Barras  Step Perfil Carga (em minutos)
5            60

## Tipo de carga por barra
Nº Barra    Tipo de Carga
1	     Residencial
2            Residencial
3            Residencial
4            Residencial
5            Residencial
default      Comercial
```