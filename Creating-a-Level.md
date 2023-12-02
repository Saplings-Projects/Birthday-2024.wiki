A level is defined by an array of pieces that includes their placements and rotations

![image](https://github.com/Saplings-Projects/Birthday-2024/assets/9286524/61b61e7b-1470-48c1-bdf2-5954d5295b75)

A piece in a level is defined by their 
* name id
* the location of their origin cell
* rotation

The **name id**  is the name of the scene piece prefab in the Pieces project folder.
This piece would have the name id "piece_2":

![image](https://github.com/Saplings-Projects/Birthday-2024/assets/9286524/ee54f8d1-a37f-4490-9aeb-60496daef43a)

The **origin cell** is the top-most, left-most cell of a shape when not rotated (as shown below). All other cells of a shape are relative to the origin cell.

![image](https://github.com/Saplings-Projects/Birthday-2024/assets/9286524/290fc740-5d71-4890-a351-8fa01b6a521f)

When setting the grid position of a piece, you input the grid coordinates of the origin cell.
In this example, the grid position would be x=0 and y=-2:

![image](https://github.com/Saplings-Projects/Birthday-2024/assets/9286524/22a9326e-d3ee-46d6-bb8d-dea3a58aaa76)

The last necessary value is the **piece rotation**. The rotation determines where the other shape cells are positioned relative to the origin cell.

![image](https://github.com/Saplings-Projects/Birthday-2024/assets/9286524/b70281ba-ddf5-4bff-b489-93d5867cdb09)

By defining pieces and combining them, the level builds the grid map based on these pieces

![image](https://github.com/Saplings-Projects/Birthday-2024/assets/9286524/e86050f5-b1dd-4836-9b2d-22ee5f91526c)

![image](https://github.com/Saplings-Projects/Birthday-2024/assets/9286524/15b6c432-d6e4-4852-b016-98b6f67f1187)

