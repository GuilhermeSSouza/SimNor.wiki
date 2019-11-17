# Sintaxe básica.  

  
## Definir Registradores:
int a;  
a = 0;  
ou  
int a = 0;  
 
  
## Operadores   
  
### Básicos  
 1.!=  
 2.== 
### Avançados  

 1.!=  
 2.==  
 3.<  
 4.>  
 5.<=   
 6.>=  


## Operações:  
* Adição  +   
* Subtração  -   
* Divisão  /  (Divisão de inteiros)  
* Multiplicação  *  
  
## Cometarios:   
Para fazer comentarios no código, basta usar a Tag '#' antes do comentario:  


## Statements:
### IF:  
if (a==b){  
instruções;  
instruções;  

}

### IF - Else:  
if (a==b){  
instruções;  
instruções;
}  
else{  
instruções;  
instruções;

}
  
## WHILE: 
while(a>=b){  
instruções;  
instruções;  
}


## Array:
Não possível definir vetores dentro simulador fazendo algo parecido como (int array; int[10] array, etc)
para usar os conceitos de array suportado por norma basta;

Array[0] + 1 ou ainda Array[1] + 1, etc ;  
 (isso irá criar o vetor dentro do simulador vetor = 2^{valor (index 0)}x 3^ valor (index 1)}x ...) isso significa que temos um vetor = [1,1,0,0] mas que o simulador entende como o valor "6"

### Operações:
Array[0] + 1; 
Array[1] -1; (só é armazenar valores maiores ou iguais a 0, se tentar Array -10; e o index for 0, sera atribuído 0 ao index )
Array[a] + ou - uma referência;

int a = 0;  
a = Array[]; retorna o vetor (valor dos produtos de potências pelos "index do vetor")
  

## Funções:  
(Funções podem retornar int ou void)

def func(){  
int a = 0;  
instruções;  
instruções;  

}  

def int func(){  
int a = 0;  
instruções;  
instruções;  
  
return a;  
}  

  
def int func_2(int a, int b, ...){  
intruções;  
  
return 1;
}


--Passando a referência da mémoria do registrador para a função func_3  

def int func_3 (ref int a){  
instruções;  
instruções;  
  

return a;  
  
}
  
  
# Definir main()  
* A função main somente podem retronar int  
* O simulador executa a partir da função main(): Todo arquivo deve possuir uma e somente uma função main   
* A função main não aceita parametros  
 

  
def int main(){  
int b = func();  
return b;  
}




  




