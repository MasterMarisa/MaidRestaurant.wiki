Hold the restaurant menu and right-click on a Waiter maid to view the current serving task queue.

![1770187269_1143084_nZjw](https://github.com/user-attachments/assets/f629420d-d537-4ca8-8b5e-65609e359985)

When a cooking task is assigned but the Waiter maid does not have enough requested dishes in her inventory, she will approach the Cook maid who issued the serving task and attempt to obtain the required dishes from her.

Once sufficient dishes are obtained, the Waiter maid will go to the nearest valid selected table—defined as a table whose top is replaceable and whose 4 item slots are not yet full—and attempt to serve the dish:
* If the table surface is empty, the maid will prioritize placing the dish as a block food on top of the table.
* Otherwise, she will insert the dish as an item into one of the table's 4 slots.

If none of the selected tables can accept any more dishes, the maid will drop the remaining items near the last selected table.