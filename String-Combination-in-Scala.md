def combinations(array :Array[Int],index :Int ,length :Int){
  
     if(length  == index){
       println(" ")
      for(j <- 0 to length){
        printf(array(j)+"  ")
      }
       return
     }else{
       for( i<- index to length){
         
         replace(array,index,i)
         combinations(array,index+1,length)
         replace(array,index,i)
       }         
      }
  }