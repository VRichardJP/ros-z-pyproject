# ros-z-pyproject

Simple `pyproject.toml`-based python project showcasing how to use ros-z to run ROS2 nodes from python with no ROS dependency.

Official documentation: <https://zettascalelabs.github.io/ros-z/>

## Caveats

- This does not build a ROS package.
- This project currently includes ros-z source code as submodule because ros-z has no release yet.

## Requirements

- [`uv`](https://docs.astral.sh/uv/)
- [`rust`](https://rust-lang.org/)
- `zenohd`, for example using `cargo install zenohd`

## Setup

```sh
# clone ./ros-z
git submodule update --init --recursive

# create and enter virtual environment
uv venv
uv sync
source .venv/bin/activate

# build ros-z-py
cd ros-z/crates/ros-z-py/
maturin develop  # --release
```

## Demo

Demos are directly taken from: <https://github.com/ZettaScaleLabs/ros-z/tree/main/crates/ros-z-py/examples>

```sh
# Terminal 0: zenoh router
zenohd

# Terminal 1: ros-z listener
uv run python ./topic_demo.py -r listener

# Terminal 2: ros-z talker
uv run python ./topic_demo.py -r talker

# Terminal 3: interop with ROS2 listener
source /opt/ros/jazzy/setup.bash
RMW_IMPLEMENTATION=rmw_zenoh_cpp
ros2 topic echo /chatter

# Terminal 4: interop with ROS2 talker
source /opt/ros/jazzy/setup.bash
RMW_IMPLEMENTATION=rmw_zenoh_cpp
ros2 topic pub /chatter std_msgs/String '{ data: "Hello from ros2 cli" }' -r 1
```

![demo](./demo.png)
