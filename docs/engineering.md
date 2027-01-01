[← Game overview](../README.md) · [Play on Roblox](https://www.roblox.com/games/77638821502223/Destroy-Everything-with-a-Spoon)

# How heavy should a wrecking ball feel?

A player can stop the crane and still land a hit. The ball keeps swinging when the brakes come on, so the timing of the stop matters as much as the approach.

| First hard swing · 148 HP left | Second hard swing · collapse |
| --- | --- |
| ![Cracks spread across a wall and window as the ball swings up](../assets/first-strike.jpg) | ![The purple house has folded down to street level](../assets/collapse.jpg) |

In a controlled Studio test, a light tap left all **390 HP** intact. The first hard swing took off 242 HP and the second brought down the house. Leaving the machine parked against the debris paid out nothing extra.

The ball moves like a pendulum. The server divides a swing into as many as five smaller steps to check for contact along the arc. Distant targets drop out early, and nearby objects reuse their bounds during the sweep. The building tracks damage and releases floors at support thresholds. That keeps the collapse readable without simulating every beam.

## Two machines and a tornado

![A bulldozer heads into traffic between Kettle Café and the clock tower](../assets/bulldozer.jpg)

The bulldozer has 66 parts and the crane has 58. Most move together. Sending every detail across the network wastes bandwidth each time a driver turns.

The server now moves a root and a seat for each machine. Each client draws the detailed model locally, right down to the wheels and blade. The server still checks who is driving, what the machine hit and who earned Scrap. A change of input goes out on the next control update. Holding the same input needs only an occasional refresh.

### What changed in Studio

Three clients ran on one Mac for about 5.5 seconds per run with full effects enabled. One player drove the bulldozer, one swung the crane and one used a tornado. The second run swapped the tornado and bulldozer players. The third restored the original roles.

| Run | Peak in (Kbps) | Peak out (Kbps) | Median frame (ms) | p95 frame (ms) | Worst frame (ms) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Before | 40.55 | 21.72 | 16.65 | 17.53 | 251.55 |
| After, swapped roles | 6.04 | 1.64 | 16.66 | 17.51 | 150.63 |
| After, original roles | 6.31 | 1.69 | 16.65 | 17.96 | 153.70 |

With the same roles, the highest sampled client receive rate fell **84.4%** and the send rate fell **92.2%**. Each peak is the highest value in its column across the three clients. The two peaks can come from different players.

The fastest client stayed near 60 FPS. Its median frame time barely changed and its 95th percentile got slightly worse. Two windows stayed near 15 FPS even when the roles changed. The median and p95 columns describe the fastest client, while the worst frame covers all three. These short local tests show a bandwidth improvement. Measuring frame rates and latency on separate devices in a live server would take another test.

[View all nine client measurements](multiplayer.csv) · [Back to the game overview](../README.md)
