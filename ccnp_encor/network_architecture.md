# Cisco Campus Network Design Basics

- A campus network is an **enterprise network** with **hundreds or thousands** of users

- When the network grows, we create so-called **switch blocks**

    ![Switch Block](./images/switch_block.png)

    - A switch block is two distribution layer switches with access layer switches beneath them

    - Each switch block is then connected to the core layer


# Spine and Leaf Architecture

![Spine and Leaf Architecture](./images/leaf_spine_topology.png)

- Each leaf switch connects to all spine switches

- The leaf switches connect to end devices like servers. The spine switches are the backbone

- The traffic path from the leaf switches to the spine switches is random so that **the traffic load is distributed among all spine switches**

- If a spine switch fails, there is only a **slight performance degradation** in the data center

- Expanding the capacity of a spine-leaf architecture is straightforward

    - When an uplink is oversubscribed, you can add a spine switch and connect all leaf switches to it

- With the spine-leaf architecture, every end device is always a **maximum of two hops away**