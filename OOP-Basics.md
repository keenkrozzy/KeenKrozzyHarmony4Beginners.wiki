OOP stands for Object-Oriented Programming.

### OK. Why are you telling me this?

Because if you know what OOP means, it will help you get into the right mindset when planning your code.

***

Here is an example of a something coded in a "procedural" manner:
> **Find car keys**
> 1. Move to Bedroom
> 2. Search Room
> 3. if Keys are Found then Go_To_Work and End Find_car_keys
> 4. Move to Living Room
> 5. Search Room
> 6. if Keys are found then Go_To_Work and End Find_car_keys
> 7. Move to Kitchen
> 8. Search Room
> 9. if Keys are Found then Go_To_Work and End Find_car_keys
> 10. Move to Bathroom
> 11. Search Room
> 12. if Keys are Found then Go_To_Work and End Find_car_keys  

Pretty simple right? Just follow the steps. But what if we have more rooms? The number of steps could get very high. What if we want to change it to look for something other than keys?

***

Here is the same example is a OOP manner:
> _Class_ **FindCarKeys**  
> _variable_ **room**  
> _variable_ **keysFound**  
> _variable_ **searching**  
>
> _Method_ **Search**(_parameter_ **room**)  
> 1. set **searching** to true  
> 2. if the current room is not equal to **room** then move to **room**  
> 3. search the **room**  
> 4. if keys are found then set **keysFound** to true  
> 5. if keys are not found then set **searching** to false  

> _Class_ **Main**  
> _variable_ **rooms**  
>
> **On Startup**  
> 1. set **rooms** to a list of the rooms in the house  
> 2. create an _instance_ of the class **FindCarKeys**  
>
> **Every 10 seconds**  
> 1. if **FindCarKeys.searching** is false and **FindCarKeys.keysFound** is false. . .  
> 2. then run **FindCarKeys.Search**(a unsearched **room** in **rooms**)  

Now this looks more complicated. Here we are using two objects. The Class Main will start automatically (don't question it).