# GolfCaddie AI

Final project for the Building AI course on MOOC

## Summary

GolfCaddie AI is an AI-based assistant that helps golfers choose the right club and shot strategy based on distance, weather, course layout, and the player's own past performance. The goal is to make smarter decisions on the course and improve scoring.

## Background

Many amateur golfers lose strokes because they choose the wrong club, underestimate wind, aim at risky targets, or do not know their real average distances. Golfers often remember their best shots, not their typical shots, which leads to poor decision-making.

This project aims to solve problems such as:

* choosing the wrong club for the actual playing conditions
* taking unnecessary risks instead of playing the statistically smarter shot
* not knowing realistic carry distances for each club
* difficulty tracking improvement over time

My personal motivation is that golf is a game where small decisions can make a big difference. AI could help regular players make better choices without needing a professional caddie.

## How is it used?

The golfer uses a mobile app before or during a round. The app receives information such as:

* distance to the target
* wind speed and direction
* elevation change
* lie type, such as fairway, rough, or bunker
* player’s historical shot data
* hazards and green position

The app then recommends a club and a safe target area. For example, instead of simply saying “hit a 7-iron,” it could say:

> Recommended shot: 7-iron aimed slightly left of the flag.  
> Reason: Your average 7-iron carry is 145 meters, and the wind is helping from the right. Avoid aiming directly at the flag because the bunker short-right has a high penalty risk.

The main users would be amateur golfers, golf coaches, and possibly golf clubs that want to offer smarter practice tools to their members.

## Data sources and AI methods

The project could use several types of data:

* player’s own shot history from a golf tracking app or launch monitor
* GPS course maps
* weather data, especially wind and temperature
* elevation data
* scorecards and performance statistics
* manually entered club distances

Useful AI methods could include:

* regression models to estimate shot distance
* classification models to predict whether a shot is likely to finish in fairway, rough, green, bunker, or water
* nearest neighbor methods to compare a current shot with similar previous shots
* reinforcement learning or optimization to recommend the lowest-risk strategy over an entire hole
* clustering to identify player tendencies, such as missing mostly left or short

A simple first version could use linear regression to predict carry distance based on club, wind, temperature, and elevation. Later, the model could become more advanced by using neural networks if enough data is available.

## Challenges

This project does not guarantee better scores. Golf is affected by many unpredictable factors, such as nerves, swing quality, bad lies, and course conditions. The system is only as good as the data it receives.

Important limitations include:

* amateur players may not have enough shot data
* GPS and weather data may be inaccurate
* recommendations could be wrong if the player’s swing changes
* the app should not slow down pace of play
* in competitions, use of AI advice may be restricted by golf rules

There is also a risk that players become too dependent on the app instead of learning course management themselves.

## What next?

The first prototype could be a simple web or mobile app where users enter their club distances and current shot conditions. The app would then recommend a club and target.

Later versions could include:

* automatic GPS course recognition
* integration with smart watches
* launch monitor data import
* personalized practice recommendations
* post-round analysis
* coach dashboard for tracking student progress
* AI-generated strategy for every hole before a round

In the future, GolfCaddie AI could become a personal digital caddie for amateur golfers.

## Acknowledgments

This idea was inspired by the Building AI course, golf GPS apps, launch monitors, and the role of professional caddies in helping players make better decisions on the course.

No external code, images, or datasets are used in this initial project idea.
