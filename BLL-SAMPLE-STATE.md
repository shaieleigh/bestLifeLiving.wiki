
   # Auth

    1 {   
          id: 1,
          username: mranderson,
          email: "Mr@Anderson.com",
       }
   

# Users

   
     1 {  
          id: 1,
          username: mranderson,
       }
     
    2 {  
          id: 2,
          username: mrsmith,
       }

    3 {  
          id: 3,
          username: demouser,
       }


# Quotes

     1 {  
          id: 1,
          quote: Life is like a box of chocolates          
       }

    2 {  
          id: 2,
          quote: Hakuna matata.         
       }

    3 {  
          id: 3,
          quote: Do or do not. There is no try.
       }
       

    4 {  
          id: 4,
          quote: Every man dies, but not every man really lives.
       }


# Appointments

     1 {  
          id: 1,
          userId: 2
          category: doctor
          date: 10/31/20
          time: 2:45PM 
          notes: checkup        
       }

    2 {  
          id: 2,
          userId: 2
          category: spa day
          date: 11/01/20
          time: 11AM        
       }

# To Do List

     1 {  
          id: 1,
          userId: 2
          title: groceries
          item: kefir, veggie chips, tp     
       }

    2 {  
          id: 2,
          userId: 2
          title: check off list 
          item: Rocky bath, appAcademy project, laundry      
       }

# Followed by:

     1 {  
          id: 2,
          followedUserId: 1
          url: heroku/bll/1    
       }

    2 {  
          id: 2,
          followedUserId: 3
          url: heroku/bll/3    
       }

# Following:

     1 {  
          id: 2,
          followingUserId: 1
          url: heroku/bll/1    
       }

    2 {  
          id: 2,
          followingUserId: 3
          url: heroku/bll/3    
       }

