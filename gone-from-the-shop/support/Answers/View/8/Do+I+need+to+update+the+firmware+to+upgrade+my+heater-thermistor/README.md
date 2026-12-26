<!-- Archive copy, not the shop's own page. -->
> Archive copy of https://web.archive.org/web/20191021232647/https://support.bondtech.se/Answers/View/8/Do+I+need+to+update+the+firmware+to+upgrade+my+heater-thermistor from 2019-10-21. Text and pictures belong to Bondtech AB.

# Do I need to update the firmware to upgrade my heater/thermistor? - Frequently Asked Questions -

8

[![](https://d17kynu4zpq5hy.cloudfront.net/igi/bondtech/AISbqghenrLEIDlM.standard)](https://support.bondtech.se/c/Frequently_Asked_Questions)

## [1. FAQ](https://support.bondtech.se/c/Frequently_Asked_Questions)

Here you can find the most frequent question we receive from our community members, grouped by category.

[12 Questions

View all](../../../Device/Frequently%20Asked%20Questions/README.md)

[![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/avatars/User/Dozuki/single-avatar-2-08.standard)](https://support.bondtech.se/User/13/Paul+Camps)

[Paul Camps

@paulcamps](https://support.bondtech.se/User/13/Paul+Camps)

Rep: 73

[Posted: May 10](README.md)

Options

* [Permalink](README.md)
* [History](https://support.bondtech.se/Answers/History/8)
* Subscribe
* Unsubscribe

# Do I need to update the firmware to upgrade my heater/thermistor?

I would like to purchase the Mosquito heater (12 V) and thermistor (450C).

Do I need to change the firmware of my 3D printer to use this high-temperature thermistor?

Answer this question
I have this problem too
Subscribed to new answers

Is this a good question?

Yes
No

Voted
 Undo

Score
1

Cancel

Add a comment

## 1 Answer

Filter by:

Most Helpful
Newest
Oldest

[![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/modal/spinner.gif)](https://support.bondtech.se/User/5/Nuno+Santiago)

[Nuno Santiago

@nunosantiago](https://support.bondtech.se/User/5/Nuno+Santiago)

Rep: 4.7k

[Posted: May 14](README.md#answer13)

Options

* [Permalink](README.md#answer13)
* [History](https://support.bondtech.se/Answers/History/13)

Before doing the purchase, be sure your printer can supply enough power. The Mosquito High Temperature Thermistor will require up to 50W.

This thermistor is not linear in its relation between current and temperature, so adjustments have to be made to the firmware, namely an update of the ADC conversion lookup table.

Now, updating the firmware or not will also depend on the firmware your printer is using.

If it is a Duet3D, native support is already enabled. Choose Slice High Temperature Thermistor.

If your 3D printer is using Marlin, the Slice High Temperature Thermistor also has native support. Choose Thermistor #67 in settings.

If you are using firmware that has no native support for this thermistor, you will need to use a different Lookup Table otherwise the printer will show the wrong temperature. You can download the right RC table with ADC [here](https://docs.google.com/spreadsheets/d/e/2PACX-1vTHfmSmnGNEuHzjCHEjkA9_DUgnCD9z5E_7Gk1BjUgBYEBtJ6Dlj3hhnFuhFeOfnIc_7zE69VS1tAbx/pubhtml).

Was this answer helpful?

Yes
No

Voted
 Undo

Score
0

Cancel

Add a comment

## Add your answer

![](https://d1ulmmr4d4i8j4.cloudfront.net/static/images/avatars/User/Dozuki/single-avatar-2-08.thumbnail)
[Paul Camps](https://support.bondtech.se/User/13/Paul+Camps)  will be eternally grateful.
