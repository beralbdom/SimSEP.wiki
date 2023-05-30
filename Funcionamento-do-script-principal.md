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

Entradas:
* `DirD` : O diretório onde está localizado o arquivo Excel contendo os perfis de carga;
* `TipoDeCarga` : O tipo de carga para o qual o perfil está sendo gerado. Pode ser 'Residencial' ou 'Comercial';
* `qi_hora` : A quantidade de instantes em uma hora, em relação ao step selecionado;
* `qi_dia` : A quantidade de instantes em um dia;
* `x_pc` : O índice da carga atual;

Saída:
* `Carga` : A matriz que armazena os perfis de carga.

A função começa lendo um arquivo de planilha do Excel chamado `PerfisdeCarga.xlsx` a partir do diretório especificado em `DirD`. Em seguida, os dados são lidos para as variáveis `horaX`, `PesosY` usando a função `xlsread`. Essas variáveis representam as horas do dia e os respectivos pesos de carga.

Em um loop for, a função itera sobre os instantes do dia `qi_dia` e usa a função `interp1` para interpolar os pesos de carga a partir das horas do dia. A função `interp1` realiza uma interpolação cúbica ("pchip") e extrapola os valores além do intervalo dos dados fornecidos. O valor interpolado é então atribuído à matriz `Carga` na posição correspondente `(i, x_pc)`, onde `i` representa o instante do dia e `x_pc` representa o índice do perfil de carga.

No final da função, a matriz `Carga` atualizada é retornada.

Essa função é usada no código principal para gerar perfis de carga com base nos tipos de carga especificados no arquivo `Dados_Iniciais.txt`. Cada perfil de carga é armazenado na matriz `Carga` para uso posterior no cálculo do despacho econômico.

### 3.3 Função "GeraCDF"
