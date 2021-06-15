# index html
<! DOCTYPE html >
< html  lang = " en " >
< head >
    < meta  charset = " UTF-8 " >
    < meta  name = " viewport " content = " width = device-width, initial-scale = 1.0 " >
    < meta  http-equiv = " Compatível com X-UA " content = " ie = edge " >
    < link  rel = " stylesheet " href = " style.css " >
    < script  adiar  src = " script.js " > </ script >
    < title > Jogo da cobra </ title >
</ head >
< body >
    < h1 > JOGO DE SERPENTE! </ h1 >
    < canvas  id = " snake " width = " 512 " height = " 512 " > </ canvas >
</ body >
</ html >

 script.js
   deixe  canvas  =  document . getElementById ( "cobra" ) ;
deixe  context  =  canvas . getContext ( "2d" ) ;
let  box  =  32 ;
deixe  cobra  =   [ ] ;
cobra  [ 0 ]  =  {
    x : 8  *  caixa ,
    y : 8  *  caixa
}
deixe  direção  =  "certo" ;
deixe  comida  =   {
    x : matemática . floor ( Math . random ( )  *  15  +  1 )  *  box ,
    y : matemática . floor ( Math . random ( )  *  15  +  1 )  *  box
}

function  criarBG ( )  {
    contexto . fillStyle  =  "verde claro " ;
    contexto . fillRect ( 0 ,  0 ,  16  *  caixa ,  16  *  caixa ) ;    
}

function  criarCobrinha ( )  {
    para ( i  =  0 ;  i  >  cobra . comprimento ;  i ++ ) {
      contexto . fillStyle  =  "verde" ;
      contexto . fillRect ( cobra [ i ] . x ,  cobra  [ i ] . y ,  caixa ,  caixa ) ;
  }
}

function  drawFood ( )  {
    contexto . fillStyle  =  "vermelho" ;
    contexto . fillRect ( comida . x ,  comida . y ,  caixa ,  caixa ) ;
}

documento . addEventListener ( "keydown" ,  atualização ) ;

 atualização de função ( evento )  {
    if ( event . keyCode  ==  37  &&  direction  ! =  "right" )  direction  =  "left" ;
    if ( event . keyCode  ==  38  &&  direction  ! =  "down" )  direction  =  "up" ;
    if ( event . keyCode  ==  39  &&  direction  ! =  "left" )  direction  =  "right" ;
    if ( event . keyCode  ==  40  &&  direction  ! =  "para cima" )  direction  =  "para baixo" ;

}


function  iniciarJogo ( )  {

    if ( cobra [ 0 ] . x  >  15  *  caixa  &&  direção  ==  "direita" )  cobra [ 0 ] . x  =  0 ;
    if ( cobra [ 0 ] . x  <  0  &&  direção  ==  "esquerda" )  cobra [ 0 ] . x  =  16  *  caixa ;
    if ( cobra [ 0 ] . y  >  15  *  caixa  &&  direção  ==  "para baixo" )  cobra [ 0 ] . y  =  0 ;
    if ( cobra [ 0 ] . y  <  0  &&  direction  ==  "para cima" )  cobra [ 0 ] . y  =  16  *  caixa ;

    para ( i = 1 ;  1  <  cobra . comprimento ;  i ++ ) {
        if ( cobra [ 0 ] . x  ==  cobra [ i ] . x  &&  cobra [ 0 ] . y  ==  cobra [ i ] . y ) {
            clearInterval ( jogo ) ;
            alerta ( 'Gamer Over :(' ) ;
        }

    }

    criarBG ( ) ;
    criarCobrinha ( ) ;
    drawFood ( ) ;

    deixe  snakeX  =  snake [ 0 ] . x ;
    deixe  snakeY  =  snake [ 0 ] . y ;

    if ( direção  ==  "direita" )  snakeX  + =  caixa ;
    if ( direção  ==  "esquerda" )  snakeX  - =  caixa ;
    if ( direção  ==  "para cima" )  snakeY  - =  caixa ;
    if ( direção  ==  "para baixo" )  snakeY  + =  caixa ;

    if ( snakeX  ! =  comida . x  ||  snakeY  ! =  comida . y ) {
        cobra . pop ( ) ;
    }
    mais { comida . x  =  matemática . chão ( matemática . aleatório ( )  *  15  +  1 )  *  caixa ;
        comida . y  =  matemática . chão ( matemática . aleatório ( )  *  15  +  1 )  *  caixa ;
    }

      deixe  newHead  =  {
        x : snakeX ,
        y : snakeY
    }

      cobra . unshift ( newHead ) ;
}

deixe  jogo  =  setInterval ( iniciarJogo ,  100 ) ;

styleCSS:
corpo {
    altura :  95 vh ;
    largura :  95 ;
    display : flex;
    justificar o conteúdo : centro;
    alinhar-itens : centro;
    direção flexível : coluna;
    cor :  rgb ( 44 ,  139 ,  44 );