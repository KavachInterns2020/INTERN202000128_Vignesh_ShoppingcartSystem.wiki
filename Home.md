Welcome to the Vignesh_ShoppingcartSystem wiki!

**# Explaination to wireframe diagram of mine Shopping cart website:**
             
           Home page :
                it consists of header(nav),footer,Body. 
               1)In header there will be company logo at the top left corner
                 and login,sign up,About us option with their respective icons.
               2)In footer there wiull always be contact number of the companies and comp info,email id
               3)In body there is a carousel image with a slight discription which is indicated by the lines and a shop now 
                 button below it
          Signup page:
                      it consists of header(nav),footer,Body 
               In body it has name,email,password input with a submit button
         login page:
                      it consists of header(nav),footer,Body 
               In body it has email,password input with a submit button and a forgot password option which is indicated by 
               line with ? and register/signup
          About us :
                     it consists of header(nav),footer,Body 
                 In header there will be company logo at the top left corner
                 and login,sign up,About us option with their respective icons.
                 And a company image with the brief bio of our shopping company 
          Dealers sign up page:
                 it consists of header(nav),footer,Body 
                 and few signup details with submit button
         Shopping page upon successful login:
                   it consists of header(nav),footer,Body 
                1) In header there will be company logo at the top left corner
                  and  and at right top corner logout,settings,cart option with their respective icons.
                2) Sidebar consists of categories where types of items with the price range excepted by the user can be 
                  selected
                3)all the items image with price description and add to cart button is displayed in blocks
                4)There is also a search bar 
         Detailed view of selected product : 
               it consists of header(nav),footer,Body 
                1) In header there will be company logo at the top left corner
                  and  and at right top corner logout,settings,cart option with their respective icons.
                2) front side top views of the item is displayed in body with their reviews and sold numbers and its 
                  descriptions and a add to cart button
         Cart(option) and brought or in process items details with prices:
                 it consists of header(nav),footer,Body 
                1) In header there will be company logo at the top left corner
                  and  and at right top corner logout,settings,cart option with their respective icons.
                2)table with columns containing item,no of item brought status whether it is recieved by the buyer
                3)tick represents recieved and o represents in process of payment along with submit button
         Password settings:
                with new password and confirm password than reset button with a footer option
         Review page : Review page with description box and autofill stars


**## Login Sequence diagram ## **
                with the message arrows used -> as user logs in with the details submission than login details are checked in verification module with recorded session  if it is valid than authorisation to access the page of website on basis of token and sessions if it is invalid it can also be verified here i.e in verification page with reply arrow  <----             
                if forgot password is pressed than checking of security q&a will be done and an email is sent to user to 
open setting option to reset password.
                when sessions and tokens are destroyed when logout from application occurs

when login is successful the <- is directed to rectangular bar

**## Sequence diagram for shopping management ##** 
               1) Upon login successful shopping management can be managed by add or edit list or delete items which is indicated by self arrow diagram and the updated item is saved
               2) in the same way the cart management is also done but it consists of listing and deleting shopping cart
in order management which will also be updated listed deleted added in the cart option is done
               3) Payment management is also carried out with these functions but the recieved item payment is kept constant and there will be no updation 
               4) in the same way the product  management is also done but it consists of listing and deleting shopping cart
in order management which will also be updated listed deleted added

**##  Usecase diagram## **
        it consists of 4 actors 
1) super admin who manages users and full applications,confirmed orders,and deliveries
                   login logout from system updateing profile and changeing password manage product ,payment and cart
2) system user can access or manage the admin manged orders delivery ,product,payment,cart,updated profile,settings to change  password except users and full application
                 
3)customers can search product add to cart and make payment, login logout from system updateing profile and changeing password 
4) Dealers can add product,update stocks,add discounts,login logout from system updateing profile and changeing password 
  


                      
               