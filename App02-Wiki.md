**App02 BMI Calculator**
----
**Description**
BMI is a measurement of your weight compared to your height, it calculates what class of healthy you are. 

-----
**Basic Units**
WHO Weight Status | BMI kg/m2
-- | --
Underweight | < 18.50
Normal | 18.5 - 24.9
Overweight | 25.0 - 29.9
Obese Class I | 30.0 - 34.9
Obese Class II | 35.0 - 39.9
Obese Class III | >= 40.0

-------
**Design**

![image](https://user-images.githubusercontent.com/115123472/223009046-d60983eb-6063-4ec7-a762-3a2e6813459f.png)

----------------
**Testing**
<html>
<body>
<!--StartFragment-->

Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments
-- | -- | -- | -- | -- | --
01 | Underweight min | height = 162.5, weight = 45.5 | BMI = 17 | 17 | No Issues found
02 | Underweight max | height = 162.5, weight = 47.1 | BMI = 18 | 18 | No Issues found
03 | Healthy min | height = 154.9, weight = 45.5 | BMI = 18 | 18 | No Issues found
04 | Healthy max | height = 154.9, weight = 59.1 | BMI = 24 | 24 | No Issues found
05 | Overweight min | height = 157.4, weight = 63.6 | BMI = 25 | 25 | No Issues found
06 | Overweight max | height = 157.4, weight = 72.7 | BMI = 29 | 29 | No Issues found
07 | Obese min | height = 152.4, weight = 70.5 | BMI = 30 | 30 | No Issues found
08 | Obese max | height = 152.4, weight = 79.5 | BMI = 34 | 34 | No Issues found

<!--EndFragment-->
</body>
</html>

![image](https://user-images.githubusercontent.com/115123472/223009577-265e1bbc-efde-4e1f-9682-e0a04ad854fc.png)

![image](https://user-images.githubusercontent.com/115123472/223009688-71ea6991-3ff4-4fdf-8a5a-ca845e58f75e.png)

![image](https://user-images.githubusercontent.com/115123472/223009796-e3c70119-0bd7-45f4-82c2-e8542201e5ef.png)

![image](https://user-images.githubusercontent.com/115123472/223009926-4d0085ea-e9a5-4e66-bf2a-c80a29316d9d.png)

![image](https://user-images.githubusercontent.com/115123472/223010040-6244d55f-505e-4459-920a-a85fb6e8a968.png)

![image](https://user-images.githubusercontent.com/115123472/223010155-5187b164-81bd-447e-bf3f-492690228055.png)

![image](https://user-images.githubusercontent.com/115123472/223010262-44f65d1a-e292-43a5-b906-20516c70daa3.png)

![image](https://user-images.githubusercontent.com/115123472/223010349-96e7edd9-da2e-49cb-a601-85758fa8654a.png)
---
**BMI Chart**
![image](https://user-images.githubusercontent.com/115123472/223010463-807b7536-5602-435a-afad-99e2e8f8fcde.png)
--- 
**Evaluation**
1.fix the spelling mistake
2. add more metrics measurements
3. have it as a website
4. have it as a console app
5. make it look nicer















