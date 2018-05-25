#include  <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <locale.h>
#include <unistd.h>


typedef  struct Palabras {
   char  *contenido;
   int tamano;
}palabra;

char* cortar(int desde,int hasta, char *palabra){
   int tam = hasta-desde;
   int i;
   char *new = (char*)malloc(sizeof(char)*tam);
   int j=0;
   for (i=desde;i<=hasta;i++){
     new[j] = palabra[i];
     j++;
   }
   new[j]='\0';
   return new;
}
char *agregar(char l,char *p){
    char *aux = (char*)malloc(sizeof(char));
    aux[0] = l;
    char *str3 = (char *) malloc(1 + strlen(aux)+ strlen(p) );
    strcpy(str3, p);
    strcat(str3, aux);
    return str3;
}
int escribir (char * filenameOut,char *text){
    FILE *file = fopen(filenameOut, "a");
    if(file == NULL)
    {
        printf("Error al abrir archivo");
    }
    fprintf(file,"%s\n",text);
    fclose(file);
   return 0;
}
int letra(char l){
  if (l!='a' &&
      l!='A' &&
      l!='b' &&
      l!='B' &&
      l!='c' &&
      l!='C' &&
      l!='d' &&
      l!='D' &&
      l!='e' &&
      l!='E' &&
      l!='f' &&
      l!='F' &&
      l!='g' &&
      l!='G' &&
      l!='h' &&
      l!='H' &&
      l!='i' &&
      l!='I' &&
      l!='j' &&
      l!='J' &&
      l!='k' &&
      l!='K' &&
      l!='l' &&
      l!='L' &&
      l!='m' &&
      l!='M' &&
      l!='n' &&
      l!='N' &&
      l!='o' &&
      l!='O' &&
      l!='p' &&
      l!='P' &&
      l!='q' &&
      l!='Q' &&
      l!='r' &&
      l!='R' &&
      l!='s' &&
      l!='S' &&
      l!='T' &&
      l!='t' &&
      l!='u' &&
      l!='U' &&
      l!='v' &&
      l!='V' &&
      l!='w' &&
      l!='W' &&
      l!='x' &&
      l!='X' &&
      l!='y' &&
      l!='Y' &&
      l!='z' &&
      l!='Z'){
      return 0;
    }
    else{
      return 1;
    }
}
int numero(char l){
  if (l!='0' &&
      l!='1' &&
      l!='2' &&
      l!='3' &&
      l!='4' &&
      l!='5' &&
      l!='6' &&
      l!='7' &&
      l!='8' &&
      l!='9')
    {
        return 0;
    }
  else {
    return 1;
  }
}
int numeros (palabra p){
  int i ;
  if ( p.tamano>0){
    for (i=0;i<p.tamano;i++){
        if (numero(p.contenido[i])==0 && numero(p.contenido[i])==0){
          return 0;
        }
    }
    return 1;
  }
  return 0;
}
int identificador(palabra p){
    int i;
    if (p.tamano >0){
        if(letra(p.contenido[0])==0){
              return 0;
        }

        for (i=0;i<p.tamano;i++){
            if (letra(p.contenido[i])==0 && numero(p.contenido[i])==0){
                return 0;
            }
        }
        return 1;
   }
    return 0;
}
int indentificar(palabra p){
  if (strcmp(p.contenido,".") == 0){
        return 1;
  }
  if (strcmp(p.contenido,"const") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"=") == 0){
      return 1;
  }
  if (strcmp(p.contenido,",") == 0){
      return 1;
  }
  if (strcmp(p.contenido,";") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"var") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"procedure") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"odd") == 0){
      return 1;
  }
  if (strcmp(p.contenido,":=") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"call") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"begin") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"end") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"if") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"then") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"while") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"do") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"+") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"-") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"*") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"/") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"(") == 0){
      return 1;
  }
  if (strcmp(p.contenido,")") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"#") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"<") == 0){
      return 1;
  }
  if (strcmp(p.contenido,"<=") == 0){
      return 1;
  }
  if (strcmp(p.contenido,">") == 0){
      return 1;
  }
  if (strcmp(p.contenido,">=") == 0){
      return 1;
  }
  return 0;
}

void descomponer(palabra p,char* filenameOut){
  int i;

  palabra Paux;
  for (i =0;i<p.tamano;i++){
      if (p.contenido[i]=='.'){
          if (indentificar(Paux)==1){
              escribir(filenameOut,Paux.contenido);
          }
          else if (identificador(Paux)==1){

              escribir (filenameOut,"IDENTIFICADOR");
          }
          else if (numeros(Paux)==1){
              escribir (filenameOut,"NUMERO");
          }
          escribir (filenameOut,".");
          p.contenido=cortar(i+1,p.tamano,p.contenido);
          p.tamano = p.tamano -(i+1);
          descomponer(p,filenameOut);
          break;
        }
      if (p.contenido[i]==','){
          if (indentificar(Paux)==1){

            escribir(filenameOut,Paux.contenido);
          }
          else if (identificador(Paux)==1){
              escribir (filenameOut,"IDENTIFICADOR");
          }
          else if (numeros(Paux)==1){
              escribir (filenameOut,"NUMERO");
          }
          escribir (filenameOut,",");
          p.contenido=cortar(i+1,p.tamano,p.contenido);
          p.tamano = p.tamano -(i+1);
          descomponer(p,filenameOut);
          break;
        }
      if (p.contenido[i]=='='){
          if (indentificar(Paux)==1){

            escribir(filenameOut,Paux.contenido);
          }
            else  if (identificador(Paux)==1){
                    escribir (filenameOut,"IDENTIFICADOR");
              }
              else if (numeros(Paux)==1){
                    escribir (filenameOut,"NUMERO");
              }
                escribir (filenameOut,"=");
              p.contenido=cortar(i+1,p.tamano,p.contenido);
              p.tamano = p.tamano -(i+1);
              descomponer(p,filenameOut);
              break;
        }
      if (p.contenido[i]==';'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
        else  if (identificador(Paux)==1){
                escribir (filenameOut,"IDENTIFICADOR");
          }
        else  if (numeros(Paux)==1){
                escribir (filenameOut,"NUMERO");
          }
          escribir (filenameOut,";");
          p.contenido=cortar(i+1,p.tamano,p.contenido);
          p.tamano = p.tamano -(i+1);
          descomponer(p,filenameOut);
          break;
        }

        /// := ///
      if (p.contenido[i]==':'){
          if(i < p.tamano -1){
             if (p.contenido[i+1]=='='){
               if (indentificar(Paux)==1){
                  escribir(filenameOut,Paux.contenido);
               }
            else   if (identificador(Paux)==1){
                      escribir (filenameOut,"IDENTIFICADOR");
               }
            else   if (numeros(Paux)==1){
                       escribir (filenameOut,"NUMERO");
               }
                escribir (filenameOut,":=");
               p.contenido=cortar(i+2,p.tamano,p.contenido);
               p.tamano = p.tamano -(i+2);
               descomponer(p,filenameOut);
               break;
             }
          }
      }
      if (p.contenido[i]=='+'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
       else if (identificador(Paux)==1){
              escribir (filenameOut,"IDENTIFICADOR");
       }
       else if (numeros(Paux)==1){
               escribir (filenameOut,"NUMERO");
       }
        escribir (filenameOut,"+");
       p.contenido=cortar(i+1,p.tamano,p.contenido);
       p.tamano = p.tamano -(i+1);
       descomponer(p,filenameOut);
       break;
      }
      if (p.contenido[i]=='-'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
        else  if (identificador(Paux)==1){
              escribir (filenameOut,"IDENTIFICADOR");
         }
        else if (numeros(Paux)==1){
                 escribir (filenameOut,"NUMERO");
         }
           escribir (filenameOut,"-");
         p.contenido=cortar(i+1,p.tamano,p.contenido);
         p.tamano = p.tamano -(i+1);
         descomponer(p,filenameOut);
         break;
          }
      if (p.contenido[i]=='*'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
          else  if (identificador(Paux)==1){
                    escribir (filenameOut,"IDENTIFICADOR");
            }
          else  if (numeros(Paux)==1){
                  escribir (filenameOut,"NUMERO");
            }
              escribir (filenameOut,"*");
            p.contenido=cortar(i+1,p.tamano,p.contenido);
            p.tamano = p.tamano -(i+1);
            descomponer(p,filenameOut);
            break;
          }
      if (p.contenido[i]=='/'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
        else  if (identificador(Paux)==1){
                  escribir (filenameOut,"IDENTIFICADOR");
          }
        else  if (numeros(Paux)==1){
                    escribir (filenameOut,"NUMERO");
          }
              escribir (filenameOut,"/");
          p.contenido=cortar(i+1,p.tamano,p.contenido);
          p.tamano = p.tamano -(i+1);
          descomponer(p,filenameOut);
          break;
      }
      if (p.contenido[i]=='('){
          if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
          }
          else  if (identificador(Paux)==1){
                  escribir (filenameOut,"IDENTIFICADOR");
                }
          else if (numeros(Paux)==1){
                  escribir (filenameOut,"NUMERO");
          }
            escribir (filenameOut,"(");
        p.contenido=cortar(i+1,p.tamano,p.contenido);
        p.tamano = p.tamano -(i+1);
        descomponer(p,filenameOut);
        break;
      }
      if (p.contenido[i]==')'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
        else if (identificador(Paux)==1){
                  escribir (filenameOut,"IDENTIFICADOR");
        }
        else if (numeros(Paux)==1){
                  escribir (filenameOut,"NUMERO");
        }
            escribir (filenameOut,")");
        p.contenido=cortar(i+1,p.tamano,p.contenido);
        p.tamano = p.tamano -(i+1);
        descomponer(p,filenameOut);
        break;
      }
        //MAYOR O IGUAL FALTA
      if (p.contenido[i]=='='){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
          else if (identificador(Paux)==1){
                    escribir (filenameOut,"IDENTIFICADOR");
          }
          else if (numeros(Paux)==1){
                    escribir (filenameOut,"NUMERO");
          }
              escribir (filenameOut,"=");
          p.contenido=cortar(i+1,p.tamano,p.contenido);
          p.tamano = p.tamano -(i+1);
          descomponer(p,filenameOut);
          break;
        }
      if (p.contenido[i]=='#'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
        else   if (identificador(Paux)==1){
                    escribir (filenameOut,"IDENTIFICADOR");
          }
        else  if (numeros(Paux)==1){
                    escribir (filenameOut,"NUMERO");
            }
          escribir (filenameOut,"#");
          p.contenido=cortar(i+1,p.tamano,p.contenido);
          p.tamano = p.tamano -(i+1);
          descomponer(p,filenameOut);
          break;
      }

      if (p.contenido[i]=='<'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
        else  if (identificador(Paux)==1){
                      escribir (filenameOut,"IDENTIFICADOR");
          }
        else  if (numeros(Paux)==1){
                      escribir (filenameOut,"NUMERO");;
          }
          if (i < p.tamano-1){
            if (p.contenido[i+1]=='='){
                       escribir (filenameOut,"<=");
                 p.contenido=cortar(i+2,p.tamano,p.contenido);
                 p.tamano = p.tamano -(i+2);
                 descomponer(p,filenameOut);
                 break;
              }
          }
          else{
              escribir (filenameOut,"<");
              p.contenido=cortar(i+1,p.tamano,p.contenido);
              p.tamano = p.tamano -(i+1);
              descomponer(p,filenameOut);
              break;
        }
      }
     /// <= ///
      if (p.contenido[i]=='>'){
        if (indentificar(Paux)==1){

          escribir(filenameOut,Paux.contenido);
        }
        else  if (identificador(Paux)==1){
                escribir (filenameOut,"IDENTIFICADOR");
          }
        else  if (numeros(Paux)==1){
                  escribir (filenameOut,"NUMERO");
          }
          if (i < p.tamano-1){
            if (p.contenido[i+1]=='='){
                 escribir (filenameOut,">=");
                 p.contenido=cortar(i+2,p.tamano,p.contenido);
                 p.tamano = p.tamano -(i+2);
                 descomponer(p,filenameOut);
                 break;
              }
          }
          else{
                escribir (filenameOut,">");
          p.contenido=cortar(i+1,p.tamano,p.contenido);
          p.tamano = p.tamano -(i+1);
          descomponer(p,filenameOut);
          break;
        }
      }
     /// >= ///
      if(numero(p.contenido[i])==0 && letra(p.contenido[i])==0){

          if (indentificar(Paux)==1){


              escribir(filenameOut,Paux.contenido);
          }
          else if (identificador(Paux)==1){
                    escribir (filenameOut,"IDENTIFICADOR");
          }
          else if (numeros(Paux)==1){
                    escribir (filenameOut,"NUMERO");
          }
          p.contenido=cortar(i+1,p.tamano,p.contenido);
          p.tamano = p.tamano -(i+1);
          descomponer(p,filenameOut);
          break;
      }

      if (i <(p.tamano-1)){
          if( numero(p.contenido[i])==1 && letra(p.contenido[i+1])==1){
            escribir (filenameOut,"NUMERO");
             p.contenido=cortar(i+1,p.tamano,p.contenido);
             p.tamano = p.tamano -(i+1);
             descomponer(p,filenameOut);
             break;
          }
     }


      Paux.contenido =(char*)malloc(sizeof(char)*(i+1));
      Paux.tamano = i+1;
      //memset(Paux.contenido, '\0', sizeof(Paux.contenido));
      strncpy(Paux.contenido, p.contenido,(i+1));
      if (i == p.tamano-1 && p.tamano !=0){

          if (indentificar(Paux)==1){

            escribir(filenameOut,Paux.contenido);
          }
          else if (identificador(Paux)==1){
                  escribir (filenameOut,"IDENTIFICADOR");
              }
          else if (numeros(Paux)==1){
                    escribir (filenameOut,"NUMERO");
            }
        }
  }
}

int leer (char *filenameIN , char* filenameOut) {
   FILE *fp;
   char c;
   int i;
   palabra p;
   p.tamano =0;
   p.contenido ="";
   int n = 0;
   fp = fopen(filenameIN,"r");
   if(fp == NULL) {
      perror("Error in opening file");
      return(-1);
   }
   FILE *file = fopen(filenameOut, "w");
   if(file == NULL){
     return -1;
   }
   fclose(file);
   do{
       c = fgetc(fp);
       if (c==' ' || c== '\n'  ){
           if (indentificar(p)==1){
             escribir (filenameOut,p.contenido);
           }
           else if (identificador(p)==1){
              escribir (filenameOut,"IDENTIFICADOR");
           }
           else if (numeros(p)==1){
                escribir (filenameOut,"NUMERO");
           }
          else{
            if (p.tamano !=0){
            //  printf("{%s}",p.contenido);
              descomponer(p,filenameOut);
            }
          }
           p.contenido ="";
           p.tamano = 0;
       }
       else if( feof(fp) ) {
         if (indentificar(p)==1){
             escribir (filenameOut,p.contenido);
         }
         else if (identificador(p)==1){
            escribir (filenameOut,"IDENTIFICADOR");
         }
         else if (numeros(p)==1){
              escribir (filenameOut,"NUMERO");
         }
        else{
          descomponer(p,filenameOut);
        }
        break;
      }
      else {
         p.contenido= agregar(c,p.contenido);
         p.tamano = p.tamano +1;
     }
   }while(1);
   fclose(fp);
   return(0);
}




int main(int argc, char **argv)
{
	if (argc == 1)
	{
		printf("Error: Faltan parametros en la linea de comandos\n");
		printf("Uso: lexico.exe archivo_entrada archivo_salida\n");
		exit(1);
	}
	else if (argc == 2)
	{
		printf("Error: Falta parametro en la linea de comandos\n");
		printf("Uso: lexico.exe archivo_entrada archivo_salida\n");
		exit(2);
	}
	else if (argc > 3)
	{
		printf("Error: Demasiados parametros en la linea de comandos\n");
		printf("Uso: lexico.exe archivo_entrada archivo_salida\n");
		exit(3);
	}
	else if (access(argv[1], F_OK) == -1 )
	{
		printf("Error: El archivo de Entrada no existe.\n");
		exit(5);
	}
	else if (access(argv[2], F_OK) != -1 )
	{
		printf("Error: El archivo de salida ya existe.\n");
		exit(5);
	}
	else if (argc == 3){
		 leer(argv[1],argv[2]);
  }
	return 0;
}
