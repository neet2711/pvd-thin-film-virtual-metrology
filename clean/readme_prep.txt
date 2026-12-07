a) few shot (constant)
At k=5 every model gets worse, in both materials. LightGBM goes from 0.825 to 1.015 on WTi. A few wafers give a noisy offset. This is also visible per block 
(WTi block 1 jumps from 0.73 to 1.68 at k=5).
Even at k=50, the correction mostly doesn’t beat doing nothing. All four AlCu models are worse than k=0, and on WTi the improvement is small, apart from Ridge.
The mean-plus-offset control gets worse too. For AlCu it’s 1.020 at k=0 and 1.059 at k=50. If the block had a stable level that was offset from training, estimating 
it from the first 50 wafers would help. It doesn’t, so the first wafers of a block aren’t representative of the rest of it.
A hypothesis for why (not tested). In Step 1, the common mode had the lowest persistence of all the modes (slow share 0.15 in AlCu, 0.35 in WTi). The overall level jumps 
around from wafer to wafer, so a few wafers estimate it poorly. The trees at k=0 already use the sensors to track part of that level.
Where the correction did help. WTi’s last block (the rows where the level drifted down in Step 1) improves from 0.95 to about 0.77–0.79 for LightGBM, and WTi Ridge improves 
overall (1.05 to 0.94), which fits its being the worst-transferring model. A reading that fits both: the correction helps when a block has a real level shift the model missed, 
and otherwise adds noise. This rests on 1–2 blocks, so treat it as a pattern to check.

What changes in the write-up. The plan’s opening sentence (“Y wafers recover most of the loss”) isn’t supported. For Question 3, the honest statement is: “A constant bias 
correction from the first k ≤ 50 wafers of a held-out block did not reduce error on average; it helped only on blocks with a clear level shift.” That’s a legitimate find

##################################################################################################################################################################################

b) few shot rolling
1. A rolling correction recovers real accuracy. These are NRMSE values, and lower is better.

	none (k=0)	window 5	window 20	window 50
AlCu LightGBM	0.788	0.632	0.647	0.656
WTi LightGBM	0.825	0.549	0.597	0.661
WTi RF	0.798	0.538	0.590	0.658

With a 5-wafer window the error drops about 20% (AlCu) and about 33% (WTi). The constant offset gave nothing. A short window beats a long one in every row.

2. This corrects my earlier explanation. I guessed that a few wafers estimate the level too noisily. But a 5-wafer window works well here, so noise isn’t the problem. The level 
wanders, so a fixed offset goes stale while a rolling one tracks it.

3. The mean-plus-offset row is the persistence baseline. It predicts the average of the last w wafers and ignores the sensors.

AlCu: persistence (0.90) is much worse than the sensor models (0.63). The sensors carry most of the information.
WTi: persistence alone (0.735) beats the uncorrected sensor models (0.80–0.83), and the combination (0.54) beats both. Sensors and recent measurements are complementary.
A consistent hypothesis, not tested: WTi’s PC1 had a higher lag-1 autocorrelation than AlCu’s (0.73 vs 0.53), so recent wafers predict the next one better.

4. Ridge catches up in AlCu after correction (0.633 vs LightGBM’s 0.632), but not in WTi (0.633 vs 0.549). In AlCu, part of the trees’ advantage under shift was handling the 
level offset, though that comes from one material.

5. Caveats for the write-up:

It assumes recent wafers are measured and fed back instantly, which is more measurement than virtual metrology normally has, so call it an upper bound.
“Previous wafers” means previous rows, and the row order is unverified.
Optionally, change .shift(1) to .shift(1 + d) to simulate a delay of d wafers. I’d skip it for now.

README answer to question 3: “A constant bias correction from the first k ≤ 50 wafers of a held-out block did not help. A rolling correction from the most recent 5 wafers cut 
error by about 20% (AlCu) and about 33% (WTi). This assumes recent wafers are measured.”

The robustness check

The ratios are model error divided by the mean predictor’s error, lower is better.

The conclusions hold. On the full data, split ordering, trees at least as good as Ridge, and the skill drop under shift are the same in both materials.
My prediction was wrong. I expected the random split to look better on the full data. It looks the same or slightly worse (AlCu LightGBM 0.56 vs 0.57). A likely reason, 
unverified: the copied-y rows have different X, so they act as mislabeled rows rather than as leaked neighbours. That also fits Ridge’s R² rising from 0.41 to 0.61 after cleaning.
Ridge is clearly hurt on AlCu (random 0.62 vs 0.71, block 0.84 vs 0.88, forward 0.95 vs 0.99), while the trees move by at most 0.07.
Two notes for the README: the full data also keeps the outlier rows and the near-constant sensors, so it isn’t a pure repeated-row test. And the “clean random” column here is 
seed 0 only, so it differs from the 5-seed average you saw earlier (0.51).