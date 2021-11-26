Utilizando o método "caucularFatura".
<h2>Teste Caixa Branca:</h2>
<h3>Grafo de Fluxo de Controle:</h3>

![CaixaBranca](https://raw.githubusercontent.com/Lukical/Canzione/main/CaixaBranca.png)

mtOutValorFatura = (((valorTarifaBase * multiplicadorTarifa) * mtInValorMedicao) * (1 - descontoConsumo));

<table border="1">    
  <tr>
    <th colspan="7"><h2>Casos de teste</h2></th>
  </tr>        
  <tr>
    <td>Caminho</td>
    <td>CT</td>
    <td>MesMedicao</td>
    <td>MultiplicadorTarifa</td>
    <td>MtInValorMedicao</td>
    <td>DescontoConsumo</td>
    <td>MtOutValorFatura</td>
  </tr>
  <tr>
    <td>A,B,D,F,H</td>
    <td>CT01</td>
    <td>3</td>
    <td>1.0</td>
    <td>1000kWh</td>
    <td>0.0</td>
    <td>R$800,00</td>
  </tr>
  <tr>
    <td>A,B,E,F,G,H</td>
    <td>CT02</td>
    <td>4</td>
    <td>1.5</td>
    <td>200kWh</td>
    <td>0.1</td>
    <td>R$216,00</td>
  </tr>
  <tr>
    <td>A,B,E,F,H</td>
    <td>CT03</td>
    <td>6</td>
    <td>1.5</td>
    <td>300kWh</td>
    <td>0.0</td>
    <td>R$360,00</td>
  </tr>
  <tr>
    <td>A,B,C,F,G,H</td>
    <td>CT04</td>
    <td>7</td>
    <td>2.0</td>
    <td>150kWh</td>
    <td>0.1</td>
    <td>R$216,00</td>
  </tr>
  <tr>
    <td>A,B,C,F,H</td>
    <td>CT05</td>
    <td>9</td>
    <td>2.0</td>
    <td>400kWh</td>
    <td>0.0</td>
    <td>R$640,00</td>
  </tr>
  <tr>
    <td>A,B,D,F,G,H</td>
    <td>CT06</td>
    <td>10</td>
    <td>1.0</td>
    <td>50kWh</td>
    <td>0.1</td>
    <td>R$36,00</td>
  </tr>
</table>

<h2>Teste Caixa Preta:</h2>

![CaixaPreta](https://raw.githubusercontent.com/Lukical/Canzione/main/CaixaPreta.png)

<table border="1">    
  <tr>
    <th colspan="4"><h2>Casos de teste</h2></th>
  </tr>        
  <tr>
    <td>CT</td>
    <td>C1</td>
    <td>C2</td>
    <td>MtOutValorFatura</td>
  </tr>
  <tr>
    <td>CT01</td>
    <td>3</td>
    <td>1000kWh</td>
    <td>R$800,00</td>
  </tr>
  <tr>
    <td>CT02</td>
    <td>4</td>
    <td>200kWh</td>
    <td>R$216,00</td>
  </tr>
  <tr>
    <td>CT03</td>
    <td>6</td>
    <td>300kWh</td>
    <td>R$360,00</td>
  </tr>
  <tr>
    <td>CT04</td>
    <td>7</td>
    <td>150kWh</td>
    <td>R$216,00</td>
  </tr>
  <tr>
    <td>CT05</td>
    <td>9</td>
    <td>400kWh</td>
    <td>R$640,00</td>
  </tr>
  <tr>
    <td>CT06</td>
    <td>10</td>
    <td>50kWh</td>
    <td>R$36,00</td>
  </tr>
</table>