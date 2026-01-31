# ProceduralHorseRace


## function protos

void advance(int horseNum, int* horses);
void printLane(int horseNum, int* horses);
void isWinner(int horseNum, int* horses);

constant int NUM-HORSES
constant int TRACK-LENGTH
*a
## main

'''
    set up randomization
    set up horses array
    5 zeros

    set keepGoing to true
    while loop to manage entire game
    while keepGoing:
        go through all the horses (for loop)
        for each horse:
            advance that horse
            print a lane for that horse
            if that horse wins:
                set keepGoing to false (get out of game)
            prompt for next turn
'''
## advance()
'''
    given horseNum and horse array
    roll a zero or one -> coin
    add coin to that horse's position value
'''

## printLane()
'''
    given horseNum and horse array
    for loop from zero to track-length -> i
        if i == current horse position:
            print horseNum
        else:
            print a dot
'''

## isWinner()
'''
    given horseNum and horse array
    result = false
    if this horse's position += track-length
        result = true
        print horseNum is the winner
    return result
'''
