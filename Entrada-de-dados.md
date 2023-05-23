### 1. Entrada de dados
O simulador toma como entrada um arquivo .txt com informações do sistema a ser analisado.

### 2. Formatação do arquivo de entrada
O arquivo de entrada deve conter a _quantidade _de barras do sistema, o _step _do perfil de carga (em segundos) e o _tipo de carga por barra_. Abaixo, tem-se um exemplo de arquivo de entrada compatível com o SimSEP.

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