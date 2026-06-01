# BeeCrowd1040-M-dia-3
Calcule a média com pesos 2,3,4 e 1 e exiba aluno aprovado ou reprovado.


beecrowd | 1040
Média 3
Adaptado por Neilor Tonin, URI  Brasil

Timelimit: 1
Leia quatro números (N1, N2, N3, N4), cada um deles com uma casa decimal, correspondente às quatro notas de um aluno. Calcule a média com pesos 2, 3, 4 e 1, respectivamente, para cada uma destas notas e mostre esta média acompanhada pela mensagem "Media: ". Se esta média for maior ou igual a 7.0, imprima a mensagem "Aluno aprovado.". Se a média calculada for inferior a 5.0, imprima a mensagem "Aluno reprovado.". Se a média calculada for um valor entre 5.0 e 6.9, inclusive estas, o programa deve imprimir a mensagem "Aluno em exame.".

No caso do aluno estar em exame, leia um valor correspondente à nota do exame obtida pelo aluno. Imprima então a mensagem "Nota do exame: " acompanhada pela nota digitada. Recalcule a média (some a pontuação do exame com a média anteriormente calculada e divida por 2). e imprima a mensagem "Aluno aprovado." (caso a média final seja 5.0 ou mais ) ou "Aluno reprovado.", (caso a média tenha ficado 4.9 ou menos). Para estes dois casos (aprovado ou reprovado após ter pego exame) apresente na última linha uma mensagem "Media final: " seguido da média final para esse aluno.

Entrada
A entrada contém quatro números de ponto flutuante correspendentes as notas dos alunos.

Saída
Todas as respostas devem ser apresentadas com uma casa decimal. As mensagens devem ser impressas conforme a descrição do problema. Não esqueça de imprimir o enter após o final de cada linha, caso contrário obterá "Presentation Error".

O QUE FAZER:
1-LER 4 doubles (n1, n2, n3, n4) para receber as 4 notas de cada aluno. 
2-calcular a média com pesos (2, 3, 4 e 1) reespectivamente
3-apresentar resultado: 1° linha-exibir mensagem "Media" com a média ao lado (se a média >= 7.0, e imprime mensagem "aluno aprovado", se <5 imprime (aluno reprovado), se >=5 e <=6.9 imprime "aluno em exame" na 2° linha
4-se o aluno estar em exame, leia um valor correspondente a nota do exame obtida pelo aluno, imprima então a mensagem "nota do exame: " + anota digitada. recalcule a media (somar a pontuação do exame com a media anteriormente calculada e dividida por 2), imprima a mensagem "aluno aprovado", caso a media final seja >5 ou "aluno reprovado" (caso a media tenha ficado 4.9 ou menos).
5-na ultima linha apresente a mensagem "media final: " seguido da media final para o aluno.
