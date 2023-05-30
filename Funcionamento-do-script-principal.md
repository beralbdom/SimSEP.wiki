### 3.1. Fluxograma do script principal
A fazer.

***
### 3.2 Função "GeraPerfil"
A função "GeraPerfil" é responsável por gerar o perfil de carga com base no arquivo Excel `SimSEP\Dados\PerfisDeCarga.xlsx` que contém os pesos dos perfis de carga.

```
function [Carga] = GeraPerfil(DirD, TipoDeCarga, qi_hora, qi_dia, x_pc, Carga)

    fileID = strcat(DirD, 'PerfisdeCarga.xlsx');
    Sheets = TipoDeCarga;
    horaX = xlsread(fileID, Sheets, 'A2:A25');
    PesosY = xlsread(fileID, Sheets, 'B2:B25');
    
    for i = 1 : qi_dia
        Carga(i, x_pc) = interp1(horaX, PesosY, (i/qi_hora), 'pchip', 'extrap');
    end
end
```

A função recebe os seguintes parâmetros:
* `DirD` : O diretório onde está localizado o arquivo Excel contendo os perfis de carga;
* `TipoDeCarga` : O tipo de carga para o qual o perfil está sendo gerado. Pode ser 'Residencial' ou 'Comercial';
* `qi_hora` : A quantidade de instantes em uma hora, em relação ao step selecionado;
* `qi_dia` : A quantidade de instantes em um dia;
* `x_pc` : O índice da carga atual;
* `Carga` : A matriz que armazena os perfis de carga.

Dentro da função, é lido o arquivo Excel e são extraídas as colunas correspondentes ao tipo de carga especificado e o peso atribuído. Em seguida, um loop é executado para cada instante do dia (variável `qi_dia`). A função `interp1` é utilizada para interpolar os valores dos perfis de carga com base nos dados lidos do arquivo Excel. O resultado é atribuído à matriz `Carga` na posição correspondente.

Dessa forma, a função "GeraPerfil" gera o perfil de carga para o tipo de carga especificado, utilizando os dados do arquivo Excel. O resultado é armazenado na matriz `Carga`.

### 3.3 Função "GeraCDF"
