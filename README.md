# Single-View Dimensional Weight Estimation for Parcel Billing

Festus Kahunla, Luke Ricciardi, Lance Elson

College of Engineering and Computing<br>
Drexel University

[Read the paper (PDF)](paper.pdf)

## Abstract

Carriers bill a light, bulky parcel by its size, with every side rounded up to a whole inch. We measure a box from one phone photo that also shows a sheet of letter paper on the floor. The sheet's known size gives the scale of the floor and the position of the camera, and one box is fitted to all the corners that are in view. With corners marked by hand, the median side error on 20 real boxes is 3.2 mm and the billed weight matches the one measured by hand with a tape for 63 of 66 photos that show the top and two sides. With no marking at all, a corner network trained on synthetic parcels and tuned on our photos gives 3.8 mm and 57 of 66, on boxes it never saw. With hand marks, a side within 2 mm of an inch mark rounds to a different inch than the hand-measured side six times as often as a side more than 5 mm from a mark. A camera fixed over a marked spot, as at a carrier's counter, measures boxes with no sheet at all, with a median error of 1.3% of a side with hand-marked corners and 2.2% with corners found by the network. Both give the tape's bill for 13 of 20 photos and stay within 3 lb of it in the others.