![](https://github.com/joeyjon123/riftCTF/blob/master/Osint%204%20Challenge.png)

For this challenge, we are given an image, carreg.png, and we need to find the brand and model of the car as well as when they were first produced.

![](https://github.com/joeyjon123/riftCTF/blob/master/carreg.png)

Looking into the plate patterns of license plates from different countries, we find that the car is from the United Kingdom. Using this knowledge, we can go to the UK government site for vehicle lookup and use the license plate in the image to get more information.

Result:
![](https://github.com/joeyjon123/riftCTF/blob/master/UK%20Plate%20Lookup.png)

We find that the car is a Ford, but we still don't know the model. Doing a reverse image search of the car tells us that it is a Ford Ka. The flag requires that we find the year that it was first produced, so we lookup production dates of Ford Ka and find that the second generation was first produced in 2008.

Flag: riftCTF{Fordka 2008}