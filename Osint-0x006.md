![](https://github.com/joeyjon123/riftCTF/blob/master/Osint%206%20Challenge.png)

For this challenge, we are given a pdf of a confirmation statement for a company called Technology Services Limited. We also see that their company number is 01867162. We are told to find how much cash they have.

Looking up Companies House and Technology Services Limited leads us to https://beta.companieshouse.gov.uk/company/01867162. One of the tabs on the website was filing history so it seemed like the answer would be there. The first document leads to the same pdf that we were given. The second document leads to a different pdf containing their latest balance sheet.

![](https://github.com/joeyjon123/riftCTF/blob/master/Balance%20Sheet.png)

Looking at the balance sheet, we see that they have £102,347 cash at the bank.

Flag: 102.3