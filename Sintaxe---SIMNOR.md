# Síntaxe básica.  
  
### Operadores 
* Básicos  
!=  
== 
* Avançados  
 !=  
 ==  
 <  
 >  
 <=  
 >=  

  
### Definir registradores:
int R_a;  
ou  
int R_a = 0;  
 
  
### Cometarios:   
Para fazer comentarios no código, basta usar a Tag '#' antes do comentario:  

### IF:  
if (a==b){  
instruções;  
instruções;  

}
  
### WHILE  
while(a>=b){  
instruções;  
instruções;  
}
  

### Definir funções:   (Funções podem retornar int ou void)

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


  
### #Passando a referência da mémoria do registrador para a função func_3  
def int func_3 (ref int R_a){  
instruções;  
instruções;  
  

return R_a;
}
  
  
### Definir main() (A função main somente podem retronar int)
O simulador executa a partir da função main(): (Todo arquivo deve possuir uma e somente uma função main)  

  
def int main(){  
int R_b = func();  
return R_b;  
}




  




