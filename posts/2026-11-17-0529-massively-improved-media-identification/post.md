# Massively Improved Media Identification

We are stating to roll out the new media classifiers that are significantly more accurate than the old ones.

The new classifiers have well over 99% accuracy for identifying media, and most of the mistakes are from media that is egregiously mislabeled on the original websites. For that final 0.X% of media that is identified wrong we still have the custom trained AI that is run on any title that is added to a user's channel that does a final verification of the media links and cleans up any mistakes made by the classifier.

### Detailed Changes to the Classifiers
- Use both logistic regression with gradient boosted trees combined to find media matches to reduce incorrect matches from using only one or the other.
- Add multiple additional parameters as input to the classifiers such as a visual comparison using a SIFT/RANSAC score based on poster similarity.
- Add Sinkhorn normalization to better detect matches based on nearby episodes.
- Adjusted score requirements to reduce false positives.
- Allow a single title to link to multiple TMDB titles automatically.
