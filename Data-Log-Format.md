# Data Log Format

Motologger initially logs CSV files to the microSD card.

## Raw CAN CSV Format

```csv
timestamp_ms,can_id,dlc,b0,b1,b2,b3,b4,b5,b6,b7
1523,0x100,8,12,34,56,78,90,AB,CD,EF