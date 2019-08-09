Game Screenshot:
![image](https://user-images.githubusercontent.com/50227522/61624713-bce4b100-acab-11e9-9fad-3f75bae0bfbe.png)
![image](https://user-images.githubusercontent.com/50227522/61624733-ca9a3680-acab-11e9-90db-23d7b2980f76.png)
![image](https://user-images.githubusercontent.com/50227522/61599271-ef65be00-ac59-11e9-95bc-ee308c8b7322.png)

Working pipeline:

0. Find the reference

     ![image](https://user-images.githubusercontent.com/50227522/61579054-9e0edf00-ab32-11e9-8be6-78c75b2a7e49.png)

00. Calculate the world size is about 1000-2000m
   Reference the landscape size, should choose 505 * 2 = 1010m 
     https://docs.unrealengine.com/en-US/Engine/Landscape/TechnicalGuide/index.html  
     https://wiki.unrealengine.com/Landscape_-_Sizes_and_Height_Guide 

     ![image](https://user-images.githubusercontent.com/50227522/61579084-078eed80-ab33-11e9-9a6c-97c0b9254050.png)

1. using the map size 505*505 in world machine

     ![image](https://user-images.githubusercontent.com/50227522/61578833-48850300-ab2f-11e9-9911-3e0364f6225d.png)

1. Creating terrain and weight/normal maps in world machine

     ![Version1](https://user-images.githubusercontent.com/50227522/61578823-1f647280-ab2f-11e9-85a8-be6a460fdd35.png)
       _First Version_
     ![Version2](https://user-images.githubusercontent.com/50227522/61578897-335ca400-ab30-11e9-814f-df58334d629a.png)
       _Second Version_
     ![Version3](https://user-images.githubusercontent.com/50227522/61578869-d06b0d00-ab2f-11e9-9ead-9ffbcc889573.png)
       _Last version_

2. UE4

   * Landscape shader

     ![image](https://user-images.githubusercontent.com/50227522/61593764-55c8ed00-ac16-11e9-8c49-7bc3c62c49ed.png)
     _First version_

     ![image](https://user-images.githubusercontent.com/50227522/61593755-37fb8800-ac16-11e9-9ab8-940c49fb72b8.png)
     _Second version_ 

     ![image](https://user-images.githubusercontent.com/50227522/61593817-0931e180-ac17-11e9-94c9-58193dfb9384.png)
     _Last version_ 
  
     ![image](https://user-images.githubusercontent.com/50227522/61594004-5616b780-ac19-11e9-94cf-0d22f320888a.png)

   * River/Pool shaders

     ![image](https://user-images.githubusercontent.com/50227522/61579199-efb86900-ab34-11e9-96dd-a51982cf4499.png)
     ![image](https://user-images.githubusercontent.com/50227522/61578918-7880d600-ab30-11e9-833c-136e06a879b2.png)
     ![image](https://user-images.githubusercontent.com/50227522/61578919-7ae33000-ab30-11e9-8b8d-4b5083c8ffd6.png)
    
   * Create river and rock with splines

     ![image](https://user-images.githubusercontent.com/50227522/61578934-ab2ace80-ab30-11e9-8bdd-6ae99682292e.png)
     ![image](https://user-images.githubusercontent.com/50227522/61579116-7a986400-ab33-11e9-9b82-7d38a07c8190.png)
      _Add river rocks by splines (Rocks in river are brighter than in inlands)_ 

     ![image](https://user-images.githubusercontent.com/50227522/61579256-afa5b600-ab35-11e9-8e55-0a376394e850.png)
      _Pool -- Water flows from left to right_
     
     ![image](https://user-images.githubusercontent.com/50227522/61579129-ce0ab200-ab33-11e9-8b9d-0cdeee3f5e64.png)
      _River flows as world position_

   * Create main landscape shader with grass - 6 kinds
       
     * LeftGround - Grass + flower + deadleaf - 兴兴向荣 富有生气 ／lower grass and leaf

       ![image](https://user-images.githubusercontent.com/50227522/61578961-00ff7680-ab31-11e9-8170-8eb217ff1da5.png)
        _Grass reach to player's knees_

     * RightGround - Field grass + fern + rock - Poor ground / higher and less grass / big rocks

       ![image](https://user-images.githubusercontent.com/50227522/61578964-05c42a80-ab31-11e9-9ab2-2194ec7a4b34.png)
         _Height of grass almost equals to player's head_
        
     * Adding grass to main terrain shader
     
       ![image](https://user-images.githubusercontent.com/50227522/61579547-ffd24780-ab38-11e9-9556-1109b98d0982.png)
        _First version_
       
       ![image](https://user-images.githubusercontent.com/50227522/61579578-796a3580-ab39-11e9-8d3b-109156b5d429.png)
        _Second version_
       
       ![image](https://user-images.githubusercontent.com/50227522/61579567-49229700-ab39-11e9-87ac-3a31196c5394.png)
        _Last version_

   * Create folliage with ProcedualFoliageVolume

     ![image](https://user-images.githubusercontent.com/50227522/61579445-bf25fe80-ab37-11e9-9ca7-f98e55d641c5.png)

     ![image](https://user-images.githubusercontent.com/50227522/61582113-3750ec00-ab59-11e9-8383-72500b826039.png)

     * LeftGround - 2 kinds of Hilltree (Tall and low)

     ![image](https://user-images.githubusercontent.com/50227522/61579495-5c813280-ab38-11e9-9b45-4836d2e5087e.png)
    
     * RightGround - 2 kinds of ScotsPine (Tall and low)

     ![image](https://user-images.githubusercontent.com/50227522/61579519-98b49300-ab38-11e9-9d20-ce4c38174dd3.png)

3. Substance designer exported road/snow/ground+rock+vegetation shaders

     Road

     ![image](https://user-images.githubusercontent.com/50227522/61579596-ca7a2980-ab39-11e9-8c73-c13bb53b3129.png)

     Snow

     ![image](https://user-images.githubusercontent.com/50227522/61579583-9a328b00-ab39-11e9-97e0-9dcc9e97add5.png)

     ground+rock+vegetation

     ![image](https://user-images.githubusercontent.com/50227522/61579599-d239ce00-ab39-11e9-86fa-052c0e6898f3.png)

4. Photoshop - Painting the road
   * Modified the shape of roads (closer -> bolder / far  -> thin)

   ![image](https://user-images.githubusercontent.com/50227522/61579911-1202b480-ab3e-11e9-8431-e00c923ff552.png)
   
My test: 

1.Get terrain information 

Way 1 - 
      * Google maps + NSGS National Map Viewer + Global Mapper + World Machine

        * Extract some height information for using in World Machine

        * [getting wrong map, forgot to transfer to grayscale gradient map.(Even tried to mail them for the unknown reason why my account was unlocked by license limitation, but finally I gave up.)] 

![image](https://user-images.githubusercontent.com/50227522/61579637-77ed3d00-ab3a-11e9-90b0-c60700394818.png)
         _Way1_

Way 2 - 
      * Try generate with google + 3d-map-generator + Atlas(photoshop plugin)

       * Atlas only can preview the scene but cannot download the mesh

       * https://www.3d-map-generator.com/heightmapper/heightmapper/#14.45/35.5524/-83.0262

       * https://www.youtube.com/watch?v=Plcyi5KvCl8&feature=youtu.be

![image](https://user-images.githubusercontent.com/50227522/61579674-e500d280-ab3a-11e9-8a74-234d80d0b485.png)

![image](https://user-images.githubusercontent.com/50227522/61579679-f1852b00-ab3a-11e9-8bc9-94c42eeb1799.png)
         _Way2_
         
Way 3 -

       * Try 3d-map-generator + Dem Earth C4D plugin

        * Too expensive plugin!

         https://www.youtube.com/watch?v=YfcBpxSmED4&list=PLj3ObCA3_eVpQJ6UW4JVn9OOStIVLCaLN


2.Generate trees from speed tree
       
       * Always crash..doesn't kind..as UE4(also UE4 always take a long time for compiling shaders..)

        * Meshes of trees creating works so far so good.

        * Bad: the leaves need replace with high quilty texture.So I give it up.

     
Assets download from unreal store:

   * Stones, trees, grass


Resolved issue :

   * Switch RG in cords for correct the river flow direction

     ![image](https://user-images.githubusercontent.com/50227522/61579852-21353280-ab3d-11e9-9980-88dbe0f98b16.png)

   * Get to know why splatting texture needs alpha
     https://www.cbloom.com/3d/techdocs/splatting.txt
   * How to control the world/local position node for the pool/river's normal map

      ![image](https://user-images.githubusercontent.com/50227522/61579866-7a04cb00-ab3d-11e9-8ec2-4bef4ab7bc48.png)

   * Some layers cannot show the painting result because of using 8 layers and with grass, too much!

     * Remove all the nodes of material but base color( Tips: do not need give a default normal node for Normal )

     * Faster compiling shader 
          https://zhuanlan.zhihu.com/p/50132167
          https://docs.unrealengine.com/en-US/Programming/Rendering/ShaderDevelopment/index.html 

   * Correct the normals of trees

      ![image](https://user-images.githubusercontent.com/50227522/61579738-aa4b6a00-ab3b-11e9-997d-53c3049870d2.png)

   * How to update pictures in github
      https://stackoverflow.com/questions/14494747/add-images-to-readme-md-on-github 
      https://www.youtube.com/watch?v=nvPOUdz5PL4 


TBD:

1.Houdini - procedural creating rocks and city(city creation might buy the software)

2.加入天气系统

3.系统性学习unreal4， 尤其是灯光
   https://forums.unrealengine.com/community/community-content-tools-and-tutorials/106867-unreal-4-lighting-academy-or-something-like-that

4.world machine继续尝试生成更为干净，表面更多变化的贴图

5.学习github版本管理(目前用的workaround方法)

6.Add River blueprint (interact with the player)

题外话：
为什么没有选择houdini？ 
和朋友讨论的过程中，朋友以过去的工作经验建议除非有比较有houdini前期管线优化的工程师帮忙做前期优化，否则将会比较费，尤其在手游中。Btw.之后也会学习用houdini制作。

Question:

1.How to get the generated/final landscape map?(base map/normal map/etc..)

2.Does it need to add heightmap into main terrain shader?

-----------------------------------------------------------------------------------------------------------------------

8-9
igg 奥运给的建议
故事背景-
1.时间
2.场景高度
3.树的分布

打光先打黑：
skylight 天光
sunlight 主光源-太阳
大气雾
高度雾 体积雾
