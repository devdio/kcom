# KAMIBOT Competition

A robot competition in which participants write a **Python** program to control the **Kamibot** robot and complete a series of missions along a line-following course.

---

## ★ Important Rules

- This competition is about writing a Python program to control the Kamibot robot and carry out the given missions.
- The Kamibot robot **must** be controlled using the Python library **pyKamipi** — <https://pypi.org/project/pyKamipi/>.
- The following functions from the `pyKamipi` library **must never be used**. Using even **one** of these functions results in **disqualification**:

```python
kamibot.move_forward(_)
kamibot.move_backward(_)
kamibot.turn_left(_)
kamibot.turn_right(_)
kamibot.turn_back(_)
```

---

## Preliminary Round

**Course size:** 1200 mm × 750 mm

### Mission Sequence

1. Turn the LED **GREEN** at **START** and depart.
2. Follow the line and **arrive at FINISH**.
3. **Rotate** the robot **180 degrees**.
4. Change the LED to **RED**.

### Rules

Every team gets two attempts.

### Mission Checklist

| # | Mission |
|---|---------|
| 1 | Start: LED GREEN |
| 2 | Move along the LINE |
| 3 | Arrival: TURN 180 degrees |
| 4 | Arrival: LED RED |

> 📹 Reference videos (omitted): `route_right_ok_01`, `route_left_ok_01` — example runs along the right and left routes.

---

## Final Round

The final round adds a **forklift pallet-carrying** mission on top of the preliminary course.

### Mission Sequence

1. At **START**, with the **LIFT lowered**, turn the LED **GREEN** and depart.
2. At **point 1**, pick up the pallet (**raise the LIFT**).
3. Move to **position 2**.
4. At **position 2**, set the pallet down.
5. **Arrive at FINISH**.
6. **Rotate 180 degrees**.
7. Change the LED to **RED**.

### Rules

1. The basic rules are the **same as the preliminary round** rules.
2. If a team **fails to move the pallet or drops it** along the way, the run is stopped.
3. The team that reaches **FINISH first and completes all missions** is the **winner**.
4. The final round is held in **2 groups**; the top team from each group competes to decide the **champion**.

### Mission Checklist

| # | Mission |
|---|---------|
| 1 | ForkLift lowered |
| 2 | Start: LED GREEN |
| 3 | Move along the LINE |
| 4 | Load the pallet |
| 5 | Unload the pallet |
| 6 | Move along the LINE |
| 7 | Arrival: TURN 180 degrees |
| 8 | Arrival: LED RED |

> 📹 Reference video (omitted): `final_ok_05` — example of a complete final-round run.

---

## ForkLift Reference

### Assembly

> 📹 Reference video (omitted): `assemble_forklift` — how to attach the forklift to the robot.

### Raising / Lowering the ForkLift

Use the `top_motor_degree` method to raise and lower the lift:

```python
def lift_up(robot):
    robot.top_motor_degree("r", 250)

def lift_down(robot):
    robot.top_motor_degree("l", 250)
```

- `lift_up` — rotates the top motor clockwise (`"r"`) by 250 degrees to **raise** the lift.
- `lift_down` — rotates the top motor counter-clockwise (`"l"`) by 250 degrees to **lower** the lift.

---

*This README summarizes the contents of `_Kamibot_Competition_en.pptx`. Embedded videos are referenced by name but omitted as requested.*
