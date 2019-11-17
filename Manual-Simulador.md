## Instalação

SimNor 1.0 (Alpha)

Instruções para executar simulador: Ubuntu 16.04.6 LTS - 18.04.6 LTS

Instalar o python 3+ Instalar o pip3 (preferencialmente o compatível com sua versão python) (Cuidado com pip do python 2.7, algumas distribuições dão conflitos de pastas quando atualiza o pip3)

Na pasta dos arquivos fontes, execute no terminal

$apt-get install python3-ply

$pip install llvmlite

$apt-get install python3-tk

$pip3 install pyyaml

Execulte o simulador:

$ python3 view.py

Obs: O simulador encontra-se em desenvolvimentos.

## Usando o Simulador

Os comandos presentes na interface e suas funções são:  

![ImagemInterface](https://github.com/GuilhermeSSouza/SimNor/blob/master/icones/ImagemManual.png)

1. Arquivos:  Que possuem os comandos  
            Novo Arquivo (Remove o código em "Código fonte" para novo arquivo);   
            Abrir - Carrega algum arquivo de código fonte;  
            Salvar - Salva arquivo;  
            Exit que fecha o simulador; 
2. Regras: Descreve os operadores contido em cada conjunto de regra; Itens 10 e 11;
3. Ajuda;   
          Exemplos: Abre uma pagina no gitHub com alguns exemplos de código;    
          Sintaxe: do simulador;  
          Issues: para reporte de bugs;  

4. Undo; Desfazer (Ctrl+z)
5. Redo; Refazer (Ctrl+Shit+z)  
5. "Ícone Vassoura" Limpa a caixa "Resultado Main" - Item 13
7. Verificar; Verifica a sintaxe do código escrito na caixa "Código-Fonte";
8. Executar; Executa o código e exibe o resultado do programa na caixa "Resultado Main"  
9. Debug; Apresenta um Debug via estados criados pelo simulador;
10. R. Avançada - Consulte Item 2 para ver o conjunto de operações suportadas;  
11. R. Básicas - Consulte Item 2 para ver o conjunto de operações suportadas;
12. Caixa de Código fonte;  
13. Caixa onde exibe o Resultado de algum programa compilado - Verificar Item 8; 


## Exemplos: 

[Exemplos de Programas](https://github.com/GuilhermeSSouza/SimNor/wiki/Exemplos)

## Sintaxe: 

[Sintaxe](https://github.com/GuilhermeSSouza/SimNor/wiki/Sintaxe---SIMNOR)