### 3.1. Fluxograma do script principal
A fazer.

***
### 3.2 Função "GeraPerfil"
Essa função é usada no código para gerar perfis de carga com base nos tipos de carga especificados no arquivo `Dados_Iniciais.txt`. Cada perfil de carga é armazenado na matriz `Carga` para uso posterior no cálculo do despacho econômico.
```
function [Carga] = GeraPerfil(DirD, TipoDeCarga, qi_hora, qi_dia, x_pc, Carga)
```

Entradas:
* `DirD` : O diretório onde está localizado o arquivo Excel contendo os perfis de carga;
* `TipoDeCarga` : O tipo de carga para o qual o perfil está sendo gerado. Pode ser 'Residencial' ou 'Comercial';
* `qi_hora` : A quantidade de instantes em uma hora, em relação ao step selecionado;
* `qi_dia` : A quantidade de instantes em um dia;
* `x_pc` : O índice da carga atual;

Saída:
* `Carga` : A matriz que armazena os perfis de carga.
<br/><br/>
```
fileID = strcat(DirD, 'PerfisdeCarga.xlsx');
    Sheets = TipoDeCarga;
    horaX = xlsread(fileID, Sheets, 'A2:A25');
    PesosY = xlsread(fileID, Sheets, 'B2:B25');
```
A função começa lendo um arquivo de planilha do Excel chamado `PerfisdeCarga.xlsx` a partir do diretório especificado em `DirD`. Em seguida, os dados são lidos para as variáveis `horaX`, `PesosY` usando a função `xlsread`. Essas variáveis representam as horas do dia e os respectivos pesos de carga.
<br/><br/>
```
for i = 1 : qi_dia
        Carga(i, x_pc) = interp1(horaX, PesosY, (i/qi_hora), 'pchip','extrap');
    end
```
Em um loop for, a função itera sobre os instantes do dia `qi_dia` e usa a função `interp1` para interpolar os pesos de carga a partir das horas do dia. A função `interp1` realiza uma interpolação cúbica ("pchip") e extrapola os valores além do intervalo dos dados fornecidos. O valor interpolado é então atribuído à matriz `Carga` na posição correspondente `(i, x_pc)`, onde `i` representa o instante do dia e `x_pc` representa o índice do perfil de carga.

No final da função, a matriz `Carga` atualizada é retornada.


***
### 3.3 Função "GeraCdf"
Essa função é usada no código para gerar os arquivos CDF com base nos perfis de carga. Cada arquivo CDF gerado contém os dados de carga atualizados para cada instante de tempo do dia.
```
function [] = GeraCdf(Carga, DirCDF, NB, qi_dia, NB_TC, x_pc)
```

Entradas:
* `Carga` : Matriz com os perfis de carga gerados pela [função "GeraPerfil"](https://github.com/beralbdom/SimSEP/wiki/Funcionamento-do-script-principal#32-fun%C3%A7%C3%A3o-geraperfil);
* `DirCDF` : Diretório para salvar os arquivos CDF gerados;
* `NB` : Número de barras;
* `qi_dia` : Quantidade de instantes em um dia;
* `NB_TC` : Matriz com os tipos de carga e as barras correspondentes;
* `x_pc` : Índice do perfil de carga.
<br/><br/>
```
for i = 1: qi_dia
  sis_file = strcat(DirCDF,'ieee',int2str(NB),'.cdf');
  fid = fopen(sis_file, 'r');
  hora=(i*24/qi_dia);horaf=fix(hora);
  min=(hora-fix(hora))*60;minr=round(min);
  if horaf <10
      horas=strcat('0',int2str(horaf));
  else
      horas=int2str(horaf);
  end
  if minr <10
      mins=strcat('0',int2str(minr));
  else
      mins=int2str(minr);
  end
  new_file=strcat(DirCDF,'ieee',int2str(NB),'_',int2str(i),'_',horas,mins,'.txt');
  filen=fopen(new_file,'wt');
```
A função começa abrindo um arquivo CDF existente para leitura. Em seguida, a função itera sobre os instantes do dia `qi_dia`. Dentro do loop, são feitas manipulações nos nomes dos arquivos para gerar um novo nome de arquivo para cada instante de tempo. Em seguida, o novo arquivo é aberto para escrita.
<br/><br/>
```
while ~feof(fid)
    tline=fgetl(fid);
    if  ~isempty(strfind(tline, 'BUS DATA FOLLOWS'))
      fprintf(filen,'%s\n',tline);
      while 1
        tline = fgetl(fid);
        if  strcmp(tline(1:4), '-999')
            fprintf(filen,'%s\n',tline);
            break
        end
        Barra = str2double(tline(1:4));
        PMW = str2double(tline(41:49));
        QMVar = str2double(tline(50:58));
        for m=1:x_pc
            if Barra==str2double(NB_TC(m,1))
                PMW = Carga(i,m)*PMW;
                QMVar = Carga(i,m)*QMVar;
                break
            elseif m==x_pc
                PMW = Carga(i,m)*PMW;
                QMVar = Carga(i,m)*QMVar;
            end
        end
```
Enquanto não chegar ao final do arquivo CDF de leitura, a função lê uma linha `tline` por vez. Se a linha contiver a string `BUS DATA FOLLOWS`, indica que os dados das barras começarão a ser lidos. Dentro do loop while, a função lê as informações das barras do arquivo CDF original e realiza algumas manipulações nos dados de potência ativa e reativa com base nos perfis de carga.
Para cada barra lida, a função verifica se ela corresponde a algum tipo de carga especificado na matriz `NB_TC`. Se corresponder, a potência ativa `PMW` e a potência reativa `QMVar` são multiplicadas pelo fator de carga correspondente ao perfil de carga e ao instante de tempo atual.
<br/><br/>
```
adicionar codigo correspondente
```
Em seguida, as potências ativa e reativa atualizadas são convertidas em strings e substituem os valores originais na linha tline. Essa linha atualizada é então escrita no novo arquivo CDF.
<br/><br/>
```
adicionar codigo correspondente
```
Quando a função encontra o valor "-999" no arquivo CDF de leitura, indica o fim dos dados das barras. O loop while é interrompido e a função continua a ler as linhas restantes do arquivo CDF original e escrevê-las no novo arquivo CDF. Após o término do loop, todos os arquivos são fechados.

***
### 3.4 Função "escreve_flow"
Essa função é usada no código para ler o arquivo CDF gerado pela [função "GeraCdf"](https://github.com/beralbdom/SimSEP/wiki/Funcionamento-do-script-principal#33-fun%C3%A7%C3%A3o-geracdf), atualizar os dados dos fluxos de potência e escrever um novo arquivo CDF com os dados atualizados.
```
function[] = escreve_flow(DirDesp, DirR, NB, im, horas, mins, V, Pt, Qt, Sb, D_BUS)
```

Entradas:
* `DirDesp` : Diretório do arquivo CDF original.
* `DirR` : Diretório para salvar o novo arquivo CDF com os dados atualizados.
* `NB` : Número de barras.
* `im` : Índice da iteração.
* `horas` : Horas no formato string.
* `mins` : Minutos no formato string.
* `V` : Vetor de magnitudes de tensão nas barras.
* `Pt` : Matriz de potência ativa nas barras.
* `Qt` : Matriz de potência reativa nas barras.
* `Sb` : Potência base do sistema.
* `D_BUS` : Matriz de demanda de potência ativa e reativa nas barras.
<br/><br/>
```
adicionar codigo correspondente
```
A função começa abrindo o arquivo CDF original para leitura `Arq_CDF` e cria um novo arquivo CDF para escrever os dados de fluxo. Em um loop while, a função lê uma linha do arquivo CDF original `Lin`. Se a linha contiver a string `BUS DATA`, indica que os dados das barras começarão a ser lidos. Dentro do loop while, a função continua lendo as linhas do arquivo até encontrar a string `-999`, indicando o fim dos dados das barras.
<br/><br/>
```
adicionar codigo correspondente
```
Dentro desse loop, a função verifica se o comprimento da linha `Lin` é maior que 100, o que indica que contém informações relevantes das barras. Para cada barra lida, a função extrai o número da barra `Barra` e o tipo de barra `Tipo`. Em seguida, são feitas manipulações nos dados de magnitude de tensão `Vcdf` e ângulo de tensão `Tetacdf` com base nos vetores `V`. As grandezas `Vcdf` e `Tetacdf` são convertidas em strings e substituem os valores originais nas posições adequadas na linha `Lin`.
<br/><br/>
```
adicionar codigo correspondente
```
Em seguida, a função verifica o tipo de barra:
* Se for do tipo 3, são realizadas manipulações nos dados de potência ativa `PGMW` e potência reativa `PGMVar` com base nas matrizes `Pt`, `Qt`, `Sb` e `D_BUS`. Os valores atualizados são convertidos em strings e substituem os valores originais nas posições adequadas.
* Se o tipo de barra for 2, apenas a potência reativa é atualizada e escrita na linha `Lin`.
<br/><br/>
```
adicionar codigo correspondente
```
Após cada modificação na linha `Lin`, ela é escrita no novo arquivo CDF `Arq_CDF_Flx`.

***
### 3.5 Função ""