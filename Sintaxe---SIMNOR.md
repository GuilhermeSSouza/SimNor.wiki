# Síntaxe básica.  

  
# Definir Registradores:
int R_a;  
R_a = 0;  
ou  
int R_a = 0;  
 
  
# Operadores   
  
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


# Operações  
* Adição  +   
* Subtração  -   
* Divisão  /  (Divisão de inteiros)  
* Multiplicação  *  
  
# Cometarios:   
Para fazer comentarios no código, basta usar a Tag '#' antes do comentario:  


# Statements
## IF:  
if (a==b){  
instruções;  
instruções;  

}

## IF - Else:  
if (a==b){  
instruções;  
instruções;
}  
else{  
instruções;  
instruções;

}
  
## WHILE  
while(a>=b){  
instruções;  
instruções;  
}
  

# Funções:  
(Funções podem retornar int ou void)

def func(){  
int R_a = 0;  
instruções;  
instruções;  

}  

def int func(){  
int R_a = 0;  
instruções;  
instruções;  
  
return R_a;  
}  

  
def int func_2(int R_a, int R_b, ...){  
intruções;  
  
return 1;
}


--Passando a referência da mémoria do registrador para a função func_3  

def int func_3 (ref int R_a){  
instruções;  
instruções;  
  

return R_a;  
  
}
  
  
# Definir main()  
* A função main somente podem retronar int  
* O simulador executa a partir da função main(): Todo arquivo deve possuir uma e somente uma função main   
* A função main não aceita parametros  
 

  
def int main(){  
int R_b = func();  
return R_b;  
}




  




