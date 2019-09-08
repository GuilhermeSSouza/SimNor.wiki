# Exemplo 1

def int main(){  
int R_a;  
R_a = 0;  
R_a = R_a +1;  

return R_a;  

}

  
# Exemplo 2  
def int func(int R_b, int R_b){  
int R_c = R_a;  
int R_c = R_c + R_b;  

return R_c;  
}  

def int main(){  
int R_f = func(1,4);  
  
return R_f;  
}


# Exemplo 3  
  
def main(){  
int R_a = 5;  
  
if(R_a == 0){  
R_a = R_a +1;  
else{  
R_a = R_a -5;  
}  
return R_a;  
}  


# Exemplo 4  

def int func(ref  int R_a){  
R_a = R_a +4;  
return R_a;  
}  
  
def int main(){  
int R_a = 3;  
func(R_a);  
  
return R_a;  
}  

# Exemplo 5  
  
def int main(){  
return 1-5;  
} 

>> return main: 0  



Observações:  
* Por definição, NORMA não assume valores negativos, sendo assim, se o valor do registrador em algum momento tiver que assumir um valor negativo, o simulador irá retornar 0 (Ou o contéudo do registrador assumirá 0, e não irá decrementar além disso)




