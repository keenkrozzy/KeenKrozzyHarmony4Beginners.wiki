OOP stands for Object-Oriented Programming.

OK. Why are you telling me this?

Because if you know what OOP means, it will help you get into the right mindset when planning your code.

Here is an example of a something coded in a "procedural" manner:
`Find car keys`
`1. Move to Bedroom`
`2. Search Room`
`3. if Keys are Found then Go_To_Work and End Find_car_keys`
`4. Move to Living Room`
`5. Search Room`
`6. if Keys are found then Go_To_Work and End Find_car_keys`
`7. Move to Kitchen`
`8. Search Room`
`9. if Keys are Found then Go_To_Work and End Find_car_keys`
`10. Move to Bathroom`
`11. Search Room`
`12. if Keys are Found then Go_To_Work and End Find_car_keys`

Here is the same example is a OOP manner:
Class FindCarKeys
variable room
variable keysFound
variable searching

Method Search(parameter room)
     set searching to true
     If currentRoom is not equal to room then Move to room
     search the room
     if keys are found then set keysFound to true
     if keys are not found then set searching to false

Class Main
variable rooms

On Startup
     set rooms to a list of the rooms in the house
     create an instance of the class FindCarKeys

Every 10 seconds
     if FindCarKeys.searching is false and FindCarKeys.keysFound is false. . .
     then run FindCarKeys.Search(a unsearched room in rooms)
