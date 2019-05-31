## Usage

- Install [FreePIE](https://andersmalmgren.github.io/FreePIE/)
- Copy ALVRFreePIE.dll to C:\Program Files (x86)\FreePIE\plugins
- Launch FreePIE
    - If FreePIE window does not come up, unblock file from property of ALVRFreePIE.dll
- Open sample*.py on freepie-samples or open your script.
- Run

## Reference

[FreePIE Reference](https://github.com/polygraphene/ALVR/wiki/FreePIE-Reference)

## Scripts

Find some ready to use scripts at [ALVR_FreePIE_scripts](https://github.com/TyborAUT/ALVR_FreePIE_scripts).

## Samples

### sample1.py

Click trackpad by keyboard "C" key.
You can press/release controller button by changing alvr.buttons. alvr.buttons is array of button. You can get button index by alvr.Id(<button name>).
```
# Click trackpad by "C" key
alvr.buttons[alvr.Id("trackpad_click")] = keyboard.getKeyDown(Key.C)
alvr.buttons[alvr.Id("trackpad_touch")] = keyboard.getKeyDown(Key.C)

# Move trackpad position by arrow keys
if keyboard.getKeyDown(Key.LeftArrow):
  alvr.trackpad[0] = -1.0
  alvr.trackpad[1] = 0.0
elif keyboard.getKeyDown(Key.UpArrow):
  alvr.trackpad[0] = 0.0
  alvr.trackpad[1] = 1.0
elif keyboard.getKeyDown(Key.RightArrow):
  alvr.trackpad[0] = 1.0
  alvr.trackpad[1] = 0.0
elif keyboard.getKeyDown(Key.DownArrow):
  alvr.trackpad[0] = 0.0
  alvr.trackpad[1] = -1.0
```

### sample2.py
Move player position by mouse.
```
global offset

if starting:
  offset = [0.0, 0.0, 0.0]

speed = 0.01
offset[0] += mouse.deltaX * speed
offset[2] += mouse.deltaY * speed

# You need to set this variable, to enable position
alvr.override_head_position = True

alvr.head_position[0] = alvr.input_head_position[0] + offset[0]
alvr.head_position[1] = alvr.input_head_position[1] + offset[1]
alvr.head_position[2] = alvr.input_head_position[2] + offset[2]

# You need to set this variable, to enable position
alvr.override_controller_position = True

alvr.controller_position[0][0] = alvr.input_controller_position[0] + offset[0]
alvr.controller_position[0][1] = alvr.input_controller_position[1] + offset[1]
alvr.controller_position[0][2] = alvr.input_controller_position[2] + offset[2]
```

### sample3.py
More complex sample. You can show message on display by setting alvr.message = "mode " + str(mode).
```
import math, time

global prev_back, mode, offset, message_time

def sign(x): return 1 if x >= 0 else -1

if starting:
  prev_back = False
  mode = 0
  offset = [0.0, 0.0, 0.0]
  message_time = 0.0

map = [["system", Key.G], ["application_menu", Key.X], ["trigger", Key.T], ["a", Key.V], ["b", Key.B], ["x", Key.N], ["y", Key.M]
, ["grip", Key.F1], ["trackpad_click", Key.F2], ["back", Key.F3], ["guide", Key.F4], ["start", Key.F5]
, ["dpad_left", Key.F6], ["dpad_up", Key.F7], ["dpad_right", Key.F8], ["dpad_down", Key.F9], ["trackpad_touch", Key.F10]]

for k in map:
  alvr.buttons[alvr.Id(k[0])] = keyboard.getKeyDown(k[1])

if prev_back != alvr.input_buttons[alvr.InputId("back")]:
  prev_back = alvr.input_buttons[alvr.InputId("back")]
  if alvr.input_buttons[alvr.InputId("back")]:
    mode = (mode + 1) % 3
    # show messageo on display
    alvr.message = "mode " + str(mode)
    message_time = time.time()

if time.time() - message_time > 2:
  # remove message after 2 seconds
  alvr.message = ""

if mode == 0:
  # trackpad guesture mode
  alvr.buttons[alvr.Id("system")] = alvr.buttons[alvr.Id("system")] or alvr.input_buttons[alvr.InputId("trigger")]
  #alvr.buttons[alvr.Id("application_menu")] = alvr.buttons[alvr.Id("application_menu")] or alvr.input_buttons[alvr.InputId("back")]

  if alvr.input_buttons[alvr.InputId("trackpad_click")]:
    if alvr.input_trackpad[0] + alvr.input_trackpad[1] > 0.0:
      if alvr.input_trackpad[0] - alvr.input_trackpad[1] > 0.0:
        # left
        alvr.buttons[alvr.Id("trigger")] = True
        alvr.trigger = 1.0
      else:
        # top
        alvr.controller_position[0] += 0.3
    else:
      if alvr.input_trackpad[0] - alvr.input_trackpad[1] > 0.0:
        # bottom
        alvr.controller_position[0] += -0.3
      else:
        # right
        alvr.buttons[alvr.Id("application_menu")] = True
elif mode == 1:
  # fly mode (buggy)
  # press upper half of trackpad to forward. bottom half to back
  if alvr.input_buttons[alvr.InputId("trackpad_click")]:
    theta = alvr.input_controller_orientation[1]
    theta2 = alvr.input_controller_orientation[2]
    speed = 0.01
    offset[0] += speed * -math.sin(theta) * sign(alvr.input_trackpad[1])
    offset[1] += speed * math.sin(theta2)
    offset[2] += speed * -math.cos(theta) * sign(alvr.input_trackpad[1])

  alvr.buttons[alvr.Id("trigger")] = alvr.buttons[alvr.Id("trigger")] or alvr.input_buttons[alvr.InputId("trigger")]
elif mode == 2:
  # passthrough mode
  alvr.buttons[alvr.Id("trackpad_click")] = alvr.buttons[alvr.Id("trackpad_click")] or alvr.input_buttons[alvr.InputId("trackpad_click")]
  alvr.buttons[alvr.Id("trackpad_touch")] = alvr.buttons[alvr.Id("trackpad_touch")] or alvr.input_buttons[alvr.InputId("trackpad_touch")]
  alvr.buttons[alvr.Id("trigger")] = alvr.buttons[alvr.Id("trigger")] or alvr.input_buttons[alvr.InputId("trigger")]
  alvr.trackpad[0] = alvr.input_trackpad[0]
  alvr.trackpad[1] = alvr.input_trackpad[1]

# You need to set trigger value correctly to get trigger click work
alvr.trigger = 1.0 if alvr.buttons[alvr.Id("trigger")] else 0.0


alvr.override_head_position = True

alvr.head_position[0] = alvr.input_head_position[0] + offset[0]
alvr.head_position[1] = alvr.input_head_position[1] + offset[1]
alvr.head_position[2] = alvr.input_head_position[2] + offset[2]

alvr.override_controller_position = True

alvr.controller_position[0] = alvr.input_controller_position[0] + offset[0]
alvr.controller_position[1] = alvr.input_controller_position[1] + offset[1]
alvr.controller_position[2] = alvr.input_controller_position[2] + offset[2]

if False:
  # watch variables on FreePIE debugger
  diagnostics.watch(alvr.input_head_orientation[0])
  diagnostics.watch(alvr.input_head_orientation[1])
  diagnostics.watch(alvr.input_head_orientation[2])
  
  diagnostics.watch(alvr.input_controller_orientation[0])
  diagnostics.watch(alvr.input_controller_orientation[1])
  diagnostics.watch(alvr.input_controller_orientation[2])
  
  diagnostics.watch(alvr.input_head_position[0])
  diagnostics.watch(alvr.input_head_position[1])
  diagnostics.watch(alvr.input_head_position[2])
  
  diagnostics.watch(alvr.input_controller_position[0])
  diagnostics.watch(alvr.input_controller_position[1])
  diagnostics.watch(alvr.input_controller_position[2])
  
  diagnostics.watch(alvr.input_trackpad[0])
  diagnostics.watch(alvr.input_trackpad[1])
  
  diagnostics.watch(alvr.input_buttons[0])
  diagnostics.watch(alvr.input_buttons[1])
  diagnostics.watch(alvr.input_buttons[2])
  diagnostics.watch(alvr.input_buttons[3])
  diagnostics.watch(alvr.input_buttons[4])
  diagnostics.watch(alvr.input_buttons[5])

```