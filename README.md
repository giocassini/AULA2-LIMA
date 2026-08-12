# AULA2-LIMA
<!DOCTYPE html> 
<html lang="pt-br">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>AULA 8</title>
    </head>
    <body>
     <!-- TABELAS -->
      <!--      
     <table> = Define a região do Cabeçalho
     <tr> = Define uma linha da tabela
     <th> = Define um cabeçalho (Deixa em negrito)
     <tbody> = Define a região do corpo
     <td> = Define uma célula (dados da tabela)
     border="1" = Adiciona bordas na tabela
      --> 
     <table border="1">
        <thead> 
            <tr>
                <th>Nome</th>
                <th>Idade</th>
                <th>Cidade</th>
            </tr>
        </thead> 
<tbody> 
     <tr>
        <td>Ana</td>
        <td>17</td>
        <td>Paris</td>
     </tr>
</tbody>
     </table>

     <!DOCTYPE html> 
<html lang="pt-br">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>AULA 8</title>
    </head>
    <body>
        <!-- COLSPAN- Mesclar Colunas -->
        <!-- Rowspan - Mesclar linha -->
       <table border="1">
       <thead> 
       <tr>
        <th>Produto</th>
        <th colspan="2">Detalhes</th>
       </tr>
     </table>
       <tbody>
        <tr>
            <td>Notebook</td>
            <td>R$ 3.000,00</td>
            <td>Em estoque</td>
        </tr>
        <tr>
            <td rospan="2">Celular</td>
            <td>R$ 2.000,00</td>
            <td>Vendido</td>
        </tr>
        <tr>
            <td>R$ 1.800,00</td>
            <td>Em estoque</td>
        </tr>
       </tbody>



