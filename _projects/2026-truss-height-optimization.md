---
layout: project
title: Truss Height Optimization
description: Truss design optimization and deformation modeling
technologies:
- Python
- Microsoft Excel
featured: false   # change to false to show only the three newest projects on your home page
image: /assets/images/Truss-hero.png
imagealt: Statics Sketcher Image of Analyzed Truss
---

## Project Overview

This project evaluates the impact of adjusting bridge height on the mass of a truss bridge. Holding bridge length, material and horizontal joint location constant, this project highlights the development and application of a custom Python script to analyze the trusses.

| Design Parameter | Design Specification |
| :--- | :--- |
| Bridge span | 12m |
| Truss height | 2.0-3.0m |
| Bridge width | 2m |
| Maximum vertical load | 30kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss|

## Simplified Equilibrium Calculations 

To begin, I drew a simplified free body diagram for the truss. 

![Hand drawn free body diagram for the truss simplified to ignore member weight]({{ '/assets/images/Truss-simplified-fbd.png' | relative_url }})
*Figure 1: Truss FBD without member weight.*

The uniformly distributed load of 30kN can be supported evenly by each half of the truss. Therefore, each side must only hold 15kN. This 15kN uniformly distributed load can then be modeled as 3.75 kN on each of the four members on the base, which each apply half of that load to the joints which they attach to. 

![Hand drawn free body diagram for the truss with loads distributed to joints, ignoring member weight]({{ '/assets/images/Truss-joint-load-fbd.png' | relative_url }})
*Figure 2: Truss FBD with load distributed to base joints.*

Since the only applied force in the x-direction is RAx, its magnitude must be zero. Now that the truss is symmetric across the DE axis, we can use symmetry to simplify calculations.

![Hand drawn free body diagrams for truss joints, ignoring member weight]({{ '/assets/images/Truss-fbds-nmw.png' | relative_url }})
*Figure 3: Joint FBDs without member weight.*

I created a python script to allow for quick calculations with varying bridge heights.

```python
#inputs
L=3 #Truss Length in m
h=2 #Bridge max height
W=15000 #Uniformly distributed load in N

#Intermediate Values
dL=(L**2+h**2)**(1/2) #m
RAy=W/2 #N
FA=W/8 #N
FC=W/4 #N
FE=W/4 #N

#FBD at joint A
AB=(dL/h)*(-RAy+FA)
AC=-AB*(L/dL)

#FBD at joint C
BC=FC
CE=AC

#FBD at joint B
BE=-AB-BC*(dL/h)
BD=AB*(L/dL)-BE*(L/dL)

#FBD at joint E
DE=FE-(h/dL)*(BE+BE)
```

## Initial Member Sizing
I chose to use aluminum for this project, since it has higher relative strength than structural steel but will not be as difficult as titanium to manufacture with. 

```python
#inputs
FOS=2
YSTal=95*(10**6)
MOEal=70*(10**9)
Dal=2710 

#Axial stress Yielding sizing for r (axial yielding only)
rab=(abs(AB)*FOS/(YSTal*np.pi))**0.5
rac=(abs(AC)*FOS/(YSTal*np.pi))**0.5
rbc=(abs(BC)*FOS/(YSTal*np.pi))**0.5
rbd=(abs(BD)*FOS/(YSTal*np.pi))**0.5
rbe=(abs(BE)*FOS/(YSTal*np.pi))**0.5
rce=(abs(CE)*FOS/(YSTal*np.pi))**0.5
rde=(abs(DE)*FOS/(YSTal*np.pi))**0.5

MAB=(rab**2)*np.pi*dL*Dal
MAC=(rac**2)*np.pi*L*Dal
MBC=(rbc**2)*np.pi*h*Dal
MBD=(rbd**2)*np.pi*L*Dal
MBE=(rbe**2)*np.pi*dL*Dal
MCE=(rce**2)*np.pi*L*Dal
MDE=(rde**2)*np.pi*h*Dal

SelfMass=2*(MAB+MAC+MBC+MBD+MBE+MCE)+MDE
```
Above are my calculations for the minimum member radius given a factor of safety of two and the necessary mass of members given the density of aluminum. I am then able to calculate the mass of the truss.

## Equilibrium and Member Sizing With Member Mass
Now that I have estimated the mass of each member, I can recalculate the internal loads in the members, this time accounting for the impacts of their own weights.

![Hand drawn truss free body diagram accounting for member weights]({{ '/assets/images/Truss-full-fbd.png' | relative_url }})
*Figure 4: Truss free body diagram accounting for member weight.*

![Hand drawn free body diagrams for joints, accounting for member weights]({{ '/assets/images/Truss-fbds-wmw.png' | relative_url }})
*Figure 5: Joint FBDs including member weight.*

I can now perform equilibrium calculations and find the minimum radii for the members accounting for their weights.

```python

#Constants
g=9.81
#Additional Member Mass Loads
RAy=W/2+SelfMass*g/2 #N

#FBD at joint A
AB=(dL/h)*(-RAy+FA+0.5*g*(MAB+MAC))
AC=-AB*(L/dL)

#FBD at joint C
BC=FC+0.5*g*(MAC+MBC+MCE)
CE=AC

#FBD at joint B
BE=-AB-BC*(dL/h)-0.5*g*(MAB+MBC+MBE+MBD)*(dL/h)
BD=AB*(L/dL)-BE*(L/dL)

#FBD at joint E
DE=FE-(h/dL)*(BE+BE)+0.5*g*(2*MCE+2*MBE+MDE)
```

```python
#Axial stress Yielding sizing for r (axial yielding only)
rab=(abs(AB)*FOS/(YSTal*np.pi))**0.5
rac=(abs(AC)*FOS/(YSTal*np.pi))**0.5
rbc=(abs(BC)*FOS/(YSTal*np.pi))**0.5
rbd=(abs(BD)*FOS/(YSTal*np.pi))**0.5
rbe=(abs(BE)*FOS/(YSTal*np.pi))**0.5
rce=(abs(CE)*FOS/(YSTal*np.pi))**0.5
rde=(abs(DE)*FOS/(YSTal*np.pi))**0.5

MAB=(rab**2)*np.pi*dL*Dal
MAC=(rac**2)*np.pi*L*Dal
MBC=(rbc**2)*np.pi*h*Dal
MBD=(rbd**2)*np.pi*L*Dal
MBE=(rbe**2)*np.pi*dL*Dal
MCE=(rce**2)*np.pi*L*Dal
MDE=(rde**2)*np.pi*h*Dal

SelfMass=2*(MAB+MAC+MBC+MBD+MBE+MCE)+MDE
```
## Standardization
Since the design is currently using cylindrical members with nonstandard manufacturing radii, I continue by rounding each radius upward to the nearest half of a millimeter. I then increase the radius of members to 2.5mm if they were previously below that to ensure that a slot for the pins can be manufactured. 
This was only needed for member DE,
since it is a zero force member under live load alone and carries only a self weight load. I then calculate the final member and truss masses.

```python
rab=max(0.0025,math.ceil(2000*rab)/2000)
rac=max(0.0025,math.ceil(2000*rac)/2000)
rbc=max(0.0025,math.ceil(2000*rbc)/2000)
rbd=max(0.0025,math.ceil(2000*rbd)/2000)
rbe=max(0.0025,math.ceil(2000*rbe)/2000)
rce=max(0.0025,math.ceil(2000*rce)/2000)
rde=max(0.0025,math.ceil(2000*rde)/2000)

MAB=(rab**2)*np.pi*dL*Dal
MAC=(rac**2)*np.pi*L*Dal
MBC=(rbc**2)*np.pi*h*Dal
MBD=(rbd**2)*np.pi*L*Dal
MBE=(rbe**2)*np.pi*dL*Dal
MCE=(rce**2)*np.pi*L*Dal
MDE=(rde**2)*np.pi*h*Dal

SelfMass=2*(MAB+MAC+MBC+MBD+MBE+MCE)+MDE
```

Finally, I repeat the member internal force calculations with the new member masses. 

```python

#Constants
g=9.81
#Additional Member Mass Loads
RAy=W/2+SelfMass*g/2 #N
FA=W/8 #N
FC=W/4 #N
FE=W/4 #N

#FBD at joint A
AB=(dL/h)*(-RAy+FA+0.5*g*(MAB+MAC))
AC=-AB*(L/dL)

#FBD at joint C
BC=FC+0.5*g*(MAC+MBC+MCE)
CE=AC

#FBD at joint B
BE=-AB-BC*(dL/h)-0.5*g*(MAB+MBC+MBE+MBD)*(dL/h)
BD=AB*(L/dL)-BE*(L/dL)

#FBD at joint E
DE=FE-(h/dL)*(BE+BE)+0.5*g*(2*MCE+2*MBE+MDE)
```

I then test that the factor of safety for each member is at least two.

```python
#Factor of Safety Calculations Axial Stress
assert 2<=np.pi*(rab**2)*YSTal/abs(AB)
assert 2<=np.pi*(rac**2)*YSTal/abs(AC)
assert 2<=np.pi*(rbc**2)*YSTal/abs(BC)
assert 2<=np.pi*(rbd**2)*YSTal/abs(BD)
assert 2<=np.pi*(rbe**2)*YSTal/abs(BE)
assert 2<=np.pi*(rce**2)*YSTal/abs(CE)
assert 2<=np.pi*(rde**2)*YSTal/abs(DE)
```
## Vertical Displacement Verification
I now ensure that my vertical displacement is within the 25mm constraint.
Since my bridge is perfectly symmetrical, the maximum vertical displacement must be along the central vertical axis. I therefore check the vertical displacements at joints D and E with the following function.

```python
def VertDisCenter(Bottom):
  vRAy=0.5

  #FBD at joint A
  vAB=(dL/h)*(-vRAy)
  vAC=-vAB*(L/dL)

  #FBD at joint C
  vBC=0
  vCE=vAC

  #FBD at joint B
  vBE=-vAB-vBC*(dL/h)
  vBD=vAB*(L/dL)-vBE*(L/dL)

  #FBD at joint D
  if Bottom==True:
      vDE=0
  else:
    vDE=-1
  
  # Cross-sectional areas (A = pi * r^2)
  AAB = np.pi * rab**2
  AAC = np.pi * rac**2
  ABC = np.pi * rbc**2
  ACE = np.pi * rce**2
  ABE = np.pi * rbe**2
  ABD = np.pi * rbd**2
  ADE = np.pi * rde**2
  
  #
  LeftHalf=((vAB*AB*dL)/(MOEal*AAB)+(vAC*AC*L)/(MOEal*AAC)+(vBC*BC*h)/(MOEal*ABC)+(vCE*CE*L)/(MOEal*ACE)+(vBE*BE*dL)/(MOEal*ABE)+(vBD*BD*L)/(MOEal*ABD))
  Center=(vDE*DE*h)/(MOEal*ADE)
  return 2*LeftHalf+Center
```

```python
#Vertical Deflection Check
dD=VertDisCenter(False)
dE=VertDisCenter(True)
assert dD<0.025 and dE<0.025
print("Passes")
```

Given that the test passes, I know that the bridge meets all design constraints. 

## Iteration
Since the bridge height can be anything between two and three meters, I iterate from two meters to three meters in 0.25m intervals recording total truss mass and maximum vertical deflection.

| Bridge Height (m) | Single Truss Mass (kg) | Maximum Vertical Deflection (mm) |
| :--- | :--- | :--- |
| 2.00 | 17.783 | 19.487 |
| 2.25 | 16.399 | 17.829 |
| 2.50 | 15.298 | 17.137 |
| 2.75 | 14.591 | 16.149 |
| 3.00 | 14.421 | 14.875 |

![Graph of Bridge Height (m) and Truss Total Mass (kg)]({{ '/assets/images/Truss-height&mass-chart.png' | relative_url }})

*Figure 6: Line graph for Bridge Height (m) and Truss Total Mass (kg).*

Note that as bridge height increases in the range, truss total mass decreases. This makes sense since as bridge height increases, horizontal forces decrease, lowering the axial force required to carry the vertical shear. 

## Final Design and Engineering Recommendations

![Hand drawn truss of final recommendation]({{ '/assets/images/Truss-final.png' | relative_url }})
*Figure 7: Dimensioned truss with final recommendations.*

| Member | Recommended Radius (mm) | Material |
| :--- | :--- | :--- |
| AB (GI) | 7.5 | Aluminum |
| AC (HI) | 6.5 | Aluminum |
| BC (GH) | 5.5 | Aluminum |
| BD (DG) | 7.5 | Aluminum |
| BE (EG) | 4.5 | Aluminum |
| CE (EH) | 6.5 | Aluminum |
| DE | 2.5 | Aluminum |

Optimal height was calculated to be three meters, giving a final mass of 14.42kg per truss or 28.84kg for both trusses. This design has a maximum vertical deflection of 14.87mm, well within the 25mm constraint.