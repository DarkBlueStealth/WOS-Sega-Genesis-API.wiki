# Screen3D
This will be added in the near future, I'm just adding it to notify people it's existence.
* ## Screen3D.Triangle()
    > This creates a 3D triangle. params are: Vector3 Vec1, Vector3 Vec2, Vector3 Vec3, Color3 Color, float Transparency, Vector3 Rotation, Vector3 
Scale, Vector3 Translate, String Image1, String Image2

    > Code example:

    > `A = Vector3.new(-100, -100, 0)
B = Vector3.new(100, -100, 0)
C = Vector3.new(100, 100, 100)
Scale = Vector3.new(1,1,1)
Translate = Vector3.new(0, 0, 300)
Q = 0
while wait(0.01) do
Q += 0.03
Rot = Vector3.new(Q,0,0)
Screen2D.ClearScreen()
Screen3D.Triangle(A, B, C,Color3.new(0.2,0.2,1),0.5,Rot, Scale, Translate)
end`