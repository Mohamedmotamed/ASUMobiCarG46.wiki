Welcome to the ASUMobiCarG46 wiki!
here I am collecting questions and some of their answers about some points of the stability of car mechanism
***
***


#  What are the advantages of using a 3 wheeled car over 4 wheel car in terms of stability calculation?

##  There are no advantages in regards to stability. Because, either way you see it, a trike (3-wheeled car) should be in balance. Meaning, the limits are much, much less when taking a corner. Meaning, the car rolls over.

## Which is not the case of a 4-Wheeled Car, because, there is no problem of balancing act. The car is always in balance, because of the even support from the four wheels at four ends of the vehicle, sharing the weight of the vehicle.

![](https://qph.ec.quoracdn.net/main-qimg-767cbac6799841df758fab4f06bd0cc0.webp)

##  A four wheeled car is always the more dynamically as well as aesthetically balanced. A three wheeled car will have much lesser stability as its Center of Gravity would shift drastically outside the car’s body causing too much of body roll. Another problem would be the suspension system. A four wheeled car has a much stable suspension geometry compared to that of a three wheeled one.

###  In short: The two cannot be compared. A four wheeler is a much more practical, logical and much much more stable than a three wheeled car.
***
***

#  Why do cars steer with their front wheels and not with their back wheels?

##  The rear or front wheel steering also depends upon the load on your vehicle. If the load is on the rear wheels then the steering is given on the front wheels to reduce the steering effort and if the load is on the front wheels then steering is provided on the rear wheels.

## There are some examples in which the steering is given on both the front and the rear wheels to reduce the turning radius of the vehicle so that the  wheels on the front steer right then the rear wheels assist the steering action by steering in the opposite direction.

## This type of steering action is called Four Wheel Steering Mechanism(4WS) and is going to be used in most of the coming vehicles to reduce their turning radii.

## But , the front wheel steering systems are not stable and hence can be implemented  on the vehicles with low working speed.

##  Because it won’t be practical…

## Lets take a case, 2 cars moving forward. You are the one in white car.

![](https://qph.ec.quoracdn.net/main-qimg-123cd32c57b22d7fab0e609c4a041d92)

## Now you want to take left turn.

OOPS!!!

![](https://qph.ec.quoracdn.net/main-qimg-682be3b793ac52b42ff55fcfdf2eb5f5)

## As we are not the only one driving on the road, so similar issues/accidents might occur with rear wheel steering.

## But yes,Rear Wheel Steering is sometimes used in addition to front wheel to improve manoeuvrability and parking.


![](https://qph.ec.quoracdn.net/main-qimg-1b2e652501aecd353fd05d28a9a110dd)

## And fork lifts usually have rear wheel steering to control the lifter end more accurately.

![](https://qph.ec.quoracdn.net/main-qimg-c8e27092d136c90d239a64cc9d47acde)

##  It would be inherently unstable. Front-wheel steering wants to self align if you take your hands off the steering wheel, rear-wheel steering wants to turn to full lock.  "But why?"  

## First thing to understand is how the force of the road interacts with the force on a tire.  The main component we are concerned with is the "mechanical trail."  

## To see the mechanical trail, you just draw an imaginary line down the axis of steering to the ground.  The distance that the point on the ground, and where the tire actually meets the ground, is the mechanical trail. 

![](https://qph.ec.quoracdn.net/main-qimg-5633ef2fac94d49ca6660de83acbeece.webp)

## Think about how the wheel just directs where you want it too...  it is because it has that trail. If the axis was directly above the contact patch, how well would that work?  (hint, terrible.) 

## The mechanical trail is added to by the pneumatic trail, created by the slug shaped contact patch that your tire actually makes with the ground...

![](https://qph.ec.quoracdn.net/main-qimg-19935dfc2f10a9d44ff270814918cca7.webp)
​
## There is a fair amount to understanding the pneumatic trail, but all you need to take from this it is that the forces between the tire and the road occur well behind the actually center line of the tire, and the axis of steer. 


## So, what occurs when you steer the car left? Lets look at how the forces act on the tires. (Note, we are going to turn the car into a 2 wheel model. One front, one rear, like a motorcycle that doesn't lean.  This is a legit method of analysis for this situation. We are looking down at the 2 tires from a birds-eye view.) 

![](https://qph.ec.quoracdn.net/main-qimg-6a03597c8fba8aab50cc9fda4b040c12.webp)
​

## Notice that red force acting on the front tire where the tire meets the ground? That force (coming from the ground) is pushing the wheel to turn back clockwise, making it go back to the straight position. Cool.  But what about rear steer?
![](https://qph.ec.quoracdn.net/main-qimg-16c4c6db15543999cd8918e1ecd1f5f2.webp)
​

## This one is a bit harder to see...  you turn your steering wheel left, so your back tires steer right.  Not a problem at low speed (in a low G turn). But driving at any normal speed where you turn into a corner, you feel the car is accelerating in the direction of the green arrows. that means the your back tire is fighting the road and dealing with that red arrow force acting on it. That force puts a clockwise torque on it.  But this time that torque is pushing it into the direction of more turning!  eek.   The higher the lateral forces, the more the car wants to turn harder.  So instead of a "self aligning torque" like the front steer car, we have an "oh shit torque."  

## If you really manhandled it you could get it back to center, but you risk overshooting and getting yourself in trouble.  These-days I am sure we could build a control system to handle this problem, but it could (potentially) be slow to respond (or likely to overshoot), and it would be much more expensive. 

## On top of that, I want my power going through the rear. No need to make the rear tires handle any extra forces then what I already impart on them.


## ## Note: If you understand the above force analysis you can see that the rear steering problem is compounded by the fact that the force vector would be in the opposite direction at low speeds on the rear tire. At some point the force vector would flip directions depending on the centripetal force the car is generating.  When that flip in direction occurs a spike in the traction required would also occur. Spikes (in this case) are bad.

## [https://www.quora.com/Why-do-cars-steer-with-their-front-wheels-and-not-with-their-back-wheels](for more answers)
***

# Why does a car have 4 wheels but an auto has only 3?
ANSWER:[HERE](https://www.quora.com/Why-does-a-car-have-4-wheels-but-an-auto-has-only-3)
 > > [https://www.edmunds.com/car-technology/what-wheel-drive.html](All About Front-, Rear-, Four-Wheel and All-Wheel Drive)