def pascal(c: Int, r: Int): Int = {
    if (c == 0 || c == r) 1
    else pascal(c - 1, r - 1) + pascal(c, r - 1)
  }



//other version
def pascal(){
    
    var r = 5
    
    var array = Array.ofDim[Int](6,11)
    
    array(0)(4) = 1
    
    for( i <- 1 until r){
      var k = 4-i
      for( j <- 0 to i+1){     
        if(k ==0 || k == 10){
          array(i)(k) = 1
        }else{ 
         array(i)(k) = array(i-1)(k-1) + array(i-1)(k+1)
        }
         k= k+2
      }
    }   
    
    for( p <- 0 until 5){
      println()
      for(q<- 0 until 9){
        if( array(p)(q) == 0)
          printf(" ")
         else
          printf(array(p)(q)+"")
      }
    }
  }