# Graph Report - MPU6050_v2  (2026-11-29)

## Corpus Check
- Corpus is ~5,381 words - fits in a single context window. You may not need a graph.

## Summary
- 18 nodes · 25 edges · 5 communities (1 shown, 4 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Conversion & Calibration
- Angle Calculation Task
- MPU Initialization
- DMA Callbacks

## God Nodes (most connected - your core abstractions)
1. `IMU_Test_Run()` - 5 edges
2. `MPU_Init()` - 4 edges
3. `MPU_Write()` - 3 edges
4. `MPU_Convert()` - 3 edges
5. `IMU_Angle_Update()` - 3 edges
6. `MPU_Int16()` - 2 edges
7. `IMU_Angle_Reset()` - 2 edges
8. `HAL_I2C_MemRxCpltCallback()` - 2 edges
9. `HAL_I2C_ErrorCallback()` - 2 edges

## Surprising Connections (you probably didn't know these)
- `IMU_Test_Run()` --calls--> `MPU_Init()`  [EXTRACTED]
  imu_test.c → imu_test.c  _Bridges community 3 → community 1_
- `IMU_Test_Run()` --calls--> `MPU_Convert()`  [EXTRACTED]
  imu_test.c → imu_test.c  _Bridges community 0 → community 1_

## Import Cycles
- None detected.

## Communities (5 total, 4 thin omitted)

### Community 1 - "Angle Calculation Task"
Cohesion: 0.50
Nodes (3): IMU_Angle_Reset(), IMU_Angle_Update(), IMU_Test_Run()

## Knowledge Gaps
- **4 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `IMU_Angle_Update()` connect `Angle Calculation Task` to `Conversion & Calibration`?**
  _High betweenness centrality (0.118) - this node is a cross-community bridge._
- **Why does `MPU_Init()` connect `MPU Initialization` to `Conversion & Calibration`, `Angle Calculation Task`?**
  _High betweenness centrality (0.067) - this node is a cross-community bridge._
- **Why does `HAL_I2C_MemRxCpltCallback()` connect `DMA Callbacks` to `Conversion & Calibration`?**
  _High betweenness centrality (0.055) - this node is a cross-community bridge._