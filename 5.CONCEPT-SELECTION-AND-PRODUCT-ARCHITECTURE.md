# **Task 1 - Assign Weights to the Objectives**

| Objectives     | Weights |
|----------------|---------|
| Safety         | 9       |
| User friendly  | 7       |
| Portability    | 5       |
| Aesthetics     | 6       |


# **Task 2: Pugh Chart for the 4 Alternative Cradle Designs**

| **Design Objectives** | **Weights** | **Parental Motorised Cradle** | **Smart IoT Cradle** | **Energy Efficient Cradle** | **Adaptive Smart Cradle** |
|-----------------------|-------------|-------------------------------|----------------------|-----------------------------|---------------------------|
| Safety                | 9           | ++                            | +                    | 0                           | DATUM                     |
| User friendly         | 7           | ++                            | +                    | 0                           | DATUM                     |
| Portability           | 5           | 0                             | 0                    | -                           | DATUM                     |
| Aesthetics            | 6           | -                             | ++                   | -                           | DATUM                     |
| Cost                  | 6           | +                             | 0                    | -                           | DATUM                     |
|                       |             |                               |                      |                             |                           |
| **Score (+)**         |             | 38                            | 21                   | 6                           | 0                         |
| **Score (-)**         |             | 6                             | 11                   | 22                          | 0                         |
| **Total**             |             | **32**                        | **10**               | **-16**                     | **0**                     |

**GENERATED CONCEPTS**

![image](https://github.com/user-attachments/assets/6704d43d-13ea-4ffd-8147-54d8b7ba9935)

 
**SELECTED CONCEPT**

![image](https://github.com/user-attachments/assets/4eb0ea79-bb26-4345-a9ca-c1df884d6e55)



# **Task 3 - Justification for the Scores Given**

| Design No. | Objective         | Score Allocated  | Justification for the Score                                             |
|------------|-------------------|------------------|-------------------------------------------------------------------------|
| 1          | Safety            | (++)             | Has more safety features compared to other four.                        |
|            | User friendly     | (++)             | Easy usage compared to all the four.                                    |
|            | Portability       | 0                | Similar to datum.                                                       |
|            | Aesthetics        | (-)              | Focuses on functionality over aesthetic appeal.                         |
|            | Cost              | (+)              | Affordable because it uses less power.                                  |
| 2          | Safety            | (+)              | Additional safety sensors for better child monitoring.                  |
|            | User friendly     | 0                | Similar to datum.                                                       |
|            | Portability       | (-)              | Heavy and harder to move due to IOT hardware.                           |
|            | Aesthetics        | (++)             | Modern sleek design.                                                    |
|            | Cost              | (-)              | Expensive due to advanced features.                                     |
| 3          | Safety            | 0                | Similar to datum.                                                       |
|            | User friendly     | (-)              | Slightly harder to operate.                                             |
|            | Portability       | (--)             | Bulky design reduces ease of movement.                                  |
|            | Aesthetics        | (++)             | Functional and stylish.                                                 |
|            | Cost              | (-)              | Expensive than datum.                                                   |
| 4          | Safety            | 0                | Similar to datum.                                                       |
|            | User friendly     | (-)              | Slightly harder to use.                                                 |
|            | Portability       | (--)             | Not portable enough compared to datum.                                  |
|            | Aesthetics        | (+)              | Looks appealing with a modern finish.                                   |
|            | Cost              | (-)              | Expensive due to advanced features.                                     |


# **PRODUCT ARCHITECTURE**

 Activity 2.1 – Functional Clustering

| Function Category     | Component                |
|-----------------------|--------------------------|
| Rocking Mechanism     | Crank Rocker Mechanism   |
| Motor Control         | DC Gear Motor            |
| Indication            | IR Sensor                |

![image](https://github.com/user-attachments/assets/5e3a71ce-0b0e-4e0f-94e2-57813a422736)



Activity 2.2 – Subsystem List

| SL. No. | Subsystem          |
|---------|--------------------|
| 1       | Rocking mechanism  |
| 2       | Motor control      |
| 3       | Indication         |


 Activity 3 – Interaction Details

 Subsystem 1 Interactions

| Type     | Subsystem 2   | Subsystem 3 |
|----------|---------------|-------------|
| Spatial  | ✅           |              |
| Data     | ✅           | ✅          | 
| Material | ✅           |             |

 Subsystem 2 Interactions

| Type     | Subsystem 1  | Subsystem 3 |
|----------|--------------|-------------|
| Spatial  | ✅          | ✅          |
| Data     | ✅          | ✅          |
| Material | ✅          |             |

 Subsystem 3 Interactions

| Type      | Subsystem 1 | Subsystem 2  |
|-----------|-------------|--------------|
| Spatial   | ✅          | ✅          |
| Data      | ✅          | ✅          |
| Material  |             |              |




