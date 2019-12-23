## 5-17: When Rails is Right

Several Destroy All Software Screencasts have shown ways to "fight" web frameworks like Rails, avoiding its design primitives. Usually these focus on using service objects instead of controllers and models. This screencast demonstrates a refactoring where Rails primitives do provide the best design after all. We start with two controllers, refactoring them to move behavior out. At the end, the controllers only do delegation and translation to and from HTTP.

Note: There's a mistake in the "Account.create_with_schema" method: it should take the account parameters from the controller. This doesn't affect any of the content of the screencast, fortunately.

## 5-18: A Day in the Life

As the last Destroy All Software screencast (at least for now), this one is weird. It covers a couple of command line scripts that never showed up in other screencasts, then shows a glimpse of what the last two years of screencast and talk preparation have looked like from my perspective: tools, organization, editing, etc. Thanks to everyone who's subscribed over the past two years! It's been real.