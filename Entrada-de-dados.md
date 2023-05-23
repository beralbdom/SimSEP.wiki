### 1. Entrada de dados
O simulador toma como entrada um arquivo .txt com informações do sistema a ser analisado.

### 2. Formatação do arquivo de entrada
O arquivo de entrada deve conter a quantidade de barras do sistema, o step do perfil de carga (em segundos) e o tipo de carga por barra. Abaixo tem-se um exemplo de arquivo de entrada compatível com o SimSEP:

```
Qt. Barras  Step Perfil Carga (em minutos)
5            60

## Tipo de Carga por Barra - Iniciar inserção de dados na linha 6. Escrever default na ultima linha
Nº Barra    Tipo de Carga
1	     Residencial
2            Residencial
3            Residencial
4            Residencial
5            Residencial
default      Comercial
```