
def triangular(){
  
    var r = 3
    var count =1
    
    for( i <- 0 to 3)
    {
      println()
      for(k <- 0 to 3-i)
        printf(" ")
      
        for(k <- 0 until i+1){
          printf(count+" ")
          count = count +1
        }
    }    
  }


//


def patternPrint(){
    
    for( i <- 0 until 7){
      var ch  = 'A'
      println()
      var count = 0
      var j=0
      
      for( j <- 0 to 6-i){
        printf((ch+j).toChar+ " ")
       
      }
       ch = (ch+ 6-i).toChar
           
     
       
       for(b <- 1 until 4*i-1){
        printf(" ")
      }
        var limit = 6-i
     
       if(i ==0){
         ch = 'F'
         limit  = limit -1
       }
       
    
      for( j <- 0 to  limit){
        printf((ch-j).toChar+" ")
      }
     
      
    }      
  }
  