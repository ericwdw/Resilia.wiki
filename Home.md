function cifraComCifraDeCesar( deslocamento, mensagem )


1)	Criar o número padrão para o alfabeto ( A = 0 e Z = 25).


2)	Utilizar o % para criar o fim no alfabeto e fazer retornar ao início ((Z + 7) % 26 = Posição 7(H)).

3)	Utilizar o código ASCII ( A = 65, B = 66,etc)

4)	A fórmula deve pegar o Código ASCII, transformar no código padrão do alfabeto, deslocar garantindo que será feito a volta ao chegar no final do código padrão do alfabeto e depois retornar ao código ASCII.


5)	Fórmula = (codigoASCII – codigoA (65) + deslocamento) % tamanhAlfa) + codigoA(65).

6)	Receber uma string. Ex var input = abacate.

7)	Tornar todas as letras maiúsculas.

8)	Criar um array que receba todas as letras do variável input separado. Ex: var inputDividido = [input.split(“”)].

9)	Criar um loop de leitura do array inputDividido ( for ( var i = 0; i < input.Dividido.length; i++)

10)	Utilizar o string.charCodeAt () para receber o valor 

