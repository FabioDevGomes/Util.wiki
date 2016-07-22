
Boa tarde pessoal, abaixo uma pequena dica para ajudar na implementação dos princípios SOLID. 

Exitem hoje imensos catálogos  sobre boas práticas para cada tipo de situação, cenário, plataforma ou domínio. Em contra-partida existem seus opostos, o maus cheiros. Para ajudar no dia a dia de um developer, é importante conhecer tanto as boas práticas quanto o outro lado da história, aquele código que quando olhamos fazemos aquela cara de que algo não cheira bem. Mas qual são essas más práticas ou maus cheiros? 
Vou dar um único exemplo pra não me estender muito, falarei então sobre Feature Envy, ou como é carinhosamente conhecido, Inveja da outra Classe. Veja abaixo um método de um controlador qualquer:

`@Get("contrato/fechar")`
`public void fechar(Contrato contrato){`

     `contrato.setData("21/07/2016");`
     `contrato.fecha();`
     `List<Pagamentos> pagamentos = contrato.gerarPagamento();`

     `if(contrato.isPessoaJuridica()){`
          `contrato.mercarEmissaoNF();`
     `} else {`
          `contrato.marcarImpostoPF();`
     `}`
`}`

Repare que o código faz uso intenso do objeto Contrato, isso pode ser um sinal de que esse código talvez devesse estar encapsulado dentro da própria classe Contrato. Claro que alguns métodos realmente precisam invocar muitas outras dependências, mas você deve ficar atento a esse tipo de situação pois as vezes, o comportamento pode estar no lugar errado tornando o código procedural e a manutenção difícil pois o desenvolvedor precisa saber todos os pontos de alteração caso a regra dessa implementação mude, e na prática ele provavelmente não sabe. Tente abstrair esse exemplo, pois podemos ter esse tipo de situação espalhada por todo o sistema.
