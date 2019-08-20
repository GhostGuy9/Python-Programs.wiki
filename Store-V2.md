
Its a store game with custom settings.

## Starting the Game

From launching the game you have the option to set the taxes of the items you have set. This is a fixed settings and can't be changed after starting. It multiplies your number by 100 to get a %. 


## Commands in Sections
Each section has its own commands.
* Buying: ("item #" "amount"), done (ends section)
* Working: again (loops week), endgame (ends game), buy (explain!!!!)

## Customizing Settings
The config.int is the default config and can't be changed

`[store]`
`items = ["bread", "candy", "apple", "chips", "milk", "cookies", "pop-tart"]`
`wholesale = ["1",".1",".5",".2",".5","2", ".50"]`
`cost = ["2",".5","1","2","3","5", "2.50"]`
`chances = [10, 20, 27, 84, 82, 73, 80]`
`rent = 150`

Above is the default settings.

Items must be as shown. You can add as many items as you want, but it might be odd when playing the game.
Wholesale is the price that you would pay for when playing.
Cost is the price that customers would pay for.
Chances are the chance that the item would be selected. (Might have coded wrong, still works)
Rent is what you pay for each Month, or 4 Weeks, going under in that state will cause you to go bankrupt.
