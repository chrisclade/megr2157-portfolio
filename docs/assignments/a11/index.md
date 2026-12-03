# A11 – Motor Selection

## Objective

The objective of this project is to continue with the tensile tester. The design parameters of the tensile tester stay the same. There must be a 2 kN load capacity, safety factor of 4, and a speed range from 1 to 50 mm/min. We are focusing on motor selection and integrating it into the tensile tester by choosing and designing mounting brackets or adapters. The goal is to ensure the crosshead moves smoothly under the controlled torque while maintaining the design requirements.



<img width="337" height="467" alt="image" src="images/image1.png" />



## Motor Selection and Attachments – Christopher Clade

We started the motor selection by listing all our knowns so we can make sure we pick a proper motor.



<img width="624" height="455" alt="image" src="images/image2.png" />



With the safety factor applied, our motor torque target is 4.12 Nm. After browsing on McMaster-Carr for a motor that meet our specifications, we decided to use the following stepper motor.



<img width="481" height="368" alt="image" src="images/image3.png" />





<img width="624" height="363" alt="image" src="images/image4.png" />





<img width="481" height="366" alt="image" src="images/image5.png" />



Looking at the Torque-Speed chart, at approximately 90 rpm the motor provides roughly 600 oz∙in. To check if this works, we converted 600 oz∙in to Nm by dividing by 141.612 oz∙in to find the torque to be 4.24 Nm which exceed our target torque.

### Motor Mounting Bracket

The motor mount bracket must have mounting holes to attach it to the motor and frame while maintaining precise alignment and accommodating clearance to access it for assembly and maintenance. Additionally, it must withstand operational torque and reaction forces. We started the design process by listing out the knowns, unknowns and sketching a FBD of our bracket design.



<img width="624" height="582" alt="image" src="images/image6.png" />





<img width="624" height="281" alt="image" src="images/image7.png" />



For the material, we went with ASTM A36 Steel because we decided it was a safe design choice and it was listed as a material in SolidWorks.



<img width="539" height="479" alt="image" src="images/image8.png" />



All the dimensions except for the thickness were chosen for convenience and so the bracket properly fits the motor and frame. With all our knowns and unknowns listed, we solved for our minimum required thickness symbolically and then numerically. We found the minimum required thickness to be 0.0132 mm.



<img width="612" height="218" alt="image" src="images/image9.png" />





<img width="624" height="456" alt="image" src="images/image10.png" />



#### Motor Mounting Bracket CAD



<img width="624" height="411" alt="image" src="images/image11.png" />



The minimum required thickness was calculated to be 0.0132 mm, but we decided on using 5 mm in CAD because it 0.0132 mm was way too small of thickness.

### Coupler Design/Selection

For the coupler, we had the choice to select or design one. We browsed on McMaster-Carr for a coupler that had suitable dimensions and settled on this one. 



<img width="624" height="475" alt="image" src="images/image12.png" />





<img width="624" height="367" alt="image" src="images/image13.png" />



This is a machinable-bore clamping coupling. We chose this because the fixed hole half was already the correct dimensions to clamp onto the motor shaft. Since the other side is machinable, we are free to cut the hole to whatever size we need. The machined hole size was chosen to be 0.25in so we could machine a smooth end on the leadscrew down to 0.25in, which is just under its minor diameter of 0.263in. That was there is a smooth contact surface between the screw and coupling which will help prevent any sort of slipping. 

Next, we had to check to see if the minimum required thickness was met by the coupling we chose. We started by listing out all our knowns, unknowns, and drawing a free body diagram.



<img width="378" height="537" alt="image" src="images/image14.png" />





<img width="624" height="229" alt="image" src="images/image15.png" />



We drew the free body diagram of the free side since that is the side we will be checking since it may not meet the requirements. Additionally, the material for the coupling was listed as 303 stainless steel. We found the yield strength for this material [on this website.](https://www.ezlok.com/303-stainless-steel-properties)



<img width="624" height="517" alt="image" src="images/image16.png" />



After symbolically solving for the thickness, we realized we were unsure how to solve for the outer diameter to use in the thickness equation. The method we ended up using was testing different values of the outer diameter in the equation for allowable shear stress until we found an outer diameter that resulted in our known allowable shear stress. A function was created in a calculator and different values for the outer diameter were plugged in and recorded in a table before we concluded that 6.87 mm was the minimum outer diameter. Using this value, we were able to solve for the minimum thickness of 0.260 mm, which means the thickness of our coupling is sufficient at 12.7 mm.



<img width="624" height="495" alt="image" src="images/image17.png" />



## Frame Design and Analysis – Sami Ali

### Frame Connections and Motor Twist

#### Design Approach

Both motors apply reaction torque to the top beam. I modeled the top connections as a pair of transverse forces that resist the combined motor moment. The calculated end forces were provided for the connector design, which was handled by my partner.

#### Knowns and Unknowns

| Known quantity | Value |
| --- | --- |
| Torque per motor, T | 6.144 N m |
| Number of motors | 2 |
| Top beam length | Approximately 350 mm |
| Assumed reaction spacing, L | 0.350 m |
| Vertical post length | 920 mm |
| Required safety factor | 4 |

The unknowns were the transverse reactions FA and FB at the ends of the top beam. Connector geometry and stress screening are documented in my partner's section.

#### Free-Body Diagram



<img width="605" height="174" alt="image" src="images/image18.png" />



I took counterclockwise moments as positive. The end-force couple carries the applied motor moment in this simplified model; local connection moments about the vertical axis are neglected. The 350 mm reaction spacing is provisional and must be updated if the final connector reaction locations give a different span. The vertical post height does not enter this top-beam equilibrium calculation.

#### Symbolic Equilibrium

Force equilibrium:

Sum Fy = 0

-FA + FB = 0

FA = FB

Moment equilibrium about the left connection:

Sum Mz,A = 0

FB L - T1 - T2 = 0

FB = (T1 + T2) / L

For identical motors: FA = FB = 2T / L

#### Numerical Solution

T_total = 2(6.144) = 12.288 N m

FA = FB = 12.288 / 0.350 = 35.11 N

Each end connection therefore resists a 35.11 N transverse force in this model, with opposite directions at the two ends. The 6.144 N m value represents the selected motor holding-torque load case.

### Top Frame FEA

#### Model Setup and Load Path



<img width="572" height="336" alt="image" src="images/image19.png" />



I created a static study of the approximately 350 mm top extrusion with its two leadscrew clearance holes and motor-mount attachment features. The material was SOLIDWORKS 6063-T5 aluminum with an assigned yield strength of 145 MPa.

| Study input | Setting |
| --- | --- |
| Beam orientation | 80 mm horizontal, 40 mm vertical |
| Fixtures | Both end faces fixed |
| Axial forces | Two 1,000 N downward loads |
| Motor moments | Two 6.144 N m moments, same direction |
| Load regions | Contact patches beneath the omega-shaped motor-mount feet |
| Model type | Beam-only linear static study with solid elements |

The fixed end faces idealize rigid connections and omit bracket/post flexibility. Split faces represented the mount-foot contact patches. The raised middle of the omega-shaped mount was not assumed to contact the beam. Each force and torque value was a total per motor interface, rather than a separate full load on every selected face.

The assumed axial load path was leadscrew to coupler, motor shaft/bearings, motor mount, and top beam. This was a modeling assumption; the motor and coupler axial capacities were not verified in my portion of the project. The two clearance-hole walls were not treated as the intended axial load-transfer surfaces.



<img width="605" height="204" alt="image" src="images/image20.png" />



#### Meshing, Troubleshooting, and Verification

The initial mesh failed. Switching to a curvature-based solid mesh allowed the model to mesh. I completed coarse, medium, and fine runs with unchanged intended geometry, material, loads, and fixtures. The curvature-based mesher adapts around geometric curvature, but I did not complete a separately verified manual local mesh-control study at the stress hot spots.

| Metric | Coarse | Medium | Fine |
| --- | --- | --- | --- |
| Maximum von Mises stress, MPa | 182.5 | 132.7 | 196.8 |
| Maximum resultant displacement URES, mm | 0.2821 | 0.2850 | 0.2848 |
| Maximum downward X displacement magnitude, mm | 0.2819 | 0.2847 | 0.2846 |
| Calculated yield safety factor | 0.795 | 1.093 | 0.737 |

The plotted X direction was used as the assembled vertical direction for this beam. The displacement magnitudes above are global extrema, not separately probed grip-centerline values. Exact mesh sizes and element counts were not supplied with the result screenshots and should be added from the saved studies.

The percentage-change equation was:

Change (%) = abs(finer result - previous result) / abs(finer result) x 100

| Comparison | Peak stress change | Peak resultant displacement change | Peak downward UX change |
| --- | --- | --- | --- |
| Coarse to medium | 37.53% | 1.02% | 0.984% |
| Medium to fine | 32.57% | 0.070% | 0.0351% |

Displacement stabilized across the refinements. Peak stress varied nonmonotonically, so peak-stress convergence was not established.

#### Stress Results and Locations



<img width="605" height="284" alt="image" src="images/image21.png" />





<img width="605" height="276" alt="image" src="images/image22.png" />





<img width="605" height="290" alt="image" src="images/image23.png" />



The change in peak location and magnitude limits interpretation of the maximum stress. A local stress concentration, idealized load application, and fixture effects are possible contributors; the screenshots do not establish which is responsible.

#### Vertical Displacement and Grip-Line Reporting



<img width="605" height="283" alt="image" src="images/image24.png" />



The largest downward X displacement was 0.2846 mm, with the most negative region near midspan. The maximum resultant displacement was 0.2848 mm. These are different quantities. The exact vertical displacement at the grip line was not separately probed, so the global downward extreme is reported as a reference rather than relabeled as an exact grip-line measurement. This beam-only model also excludes crosshead and connection compliance.

#### Factor of Safety and Limitations

N_yield = Sy / sigma_VM,max

N_yield,fine = 145 / 196.8 = 0.737

The preliminary fine-mesh safety factor was below the required 4 and below first yield. The beam therefore did not demonstrate the required yield margin in this model. Because the computed peak exceeds the assigned yield strength, the linear-elastic analysis does not predict the actual post-yield response.

I had difficulty confirming the idealized force/torque placement and implementing local mesh refinement. These issues limited verification and may have affected the peak stress, but they were not proven causes of the low safety factor. Further investigation is required to separate physical design limitations from modeling effects.

#### Bending, Twisting, and Warping

The deformation plots show the greatest movement around the middle of the span and low movement at the restrained ends, consistent with beam bending. The motor reaction moments also introduce a twisting tendency. The plots do not independently quantify twist angle or section warping. The displayed deformations are magnified for visualization and should not be interpreted as actual-scale movement.

#### Optimization Pass

I propose adding properly attached load-spreading plates beneath the motor-mount feet to distribute the forces and reaction torques across a larger area of the extrusion. Local reinforcement near the leadscrew openings could reduce flange distortion. Larger fillets could reduce sharp transitions in custom reinforcement parts where manufacturing permits them.

These changes may shift the critical stress locations from the hole region to reinforcement edges, fastener holes, or frame connections. The modified design was not simulated, so these shifts and any safety-factor improvement remain predictions. A repeat study with verified load transfer and local mesh refinement is needed before claiming the required safety factor.

### Vertical Frame FEA

#### Model Setup and Load Path

I evaluated one 920 mm vertical extrusion using a static solid-element study. The model used 6063-T5 aluminum with an assigned yield strength of 145 MPa. One end represented the fixed lower frame connection; the opposite end represented the top-beam connection. The member's angled position on screen does not change these physical roles.

| Study input | Value |
| --- | --- |
| Post length | 920 mm |
| Fixed region | Lower connection represented by a fixed end face |
| Axial compression | 1,000 N, along the post toward the fixed end |
| Transverse force | 35.11 N, perpendicular to the post |
| Axial/assembled vertical displacement component | UZ |
| Material yield strength | 145 MPa |

The transverse load was derived from Step 4. The other post would carry the opposite transverse reaction in the symmetric end-force model. I did not add the motor torque directly to this isolated post because the transverse force already represents its transferred effect in that model.

Axial compression travels from the upper connection through the extrusion to the lower support. The transverse force creates bending, with the largest bending moment near the restrained end. Fixing an entire end idealizes the connection and excludes joint slip and base flexibility.

#### Meshing and Verification

I completed a coarse baseline and two refinements, medium and fine, using solid meshes. No separately verified manual local refinement at the fixed-end stress hot spot was completed. Exact element sizes and counts should be inserted from the saved mesh details.

| Metric | Coarse | Medium | Fine |
| --- | --- | --- | --- |
| Maximum von Mises stress, MPa | 2.675 | 2.397 | 2.850 |
| Minimum axial UZ, mm | -0.01769 | -0.01768 | -0.01769 |
| Maximum downward axial displacement magnitude, mm | 0.01769 | 0.01768 | 0.01769 |
| Calculated yield safety factor | 54.2 | 60.5 | 50.9 |

| Comparison | Peak stress change | Downward axial displacement change |
| --- | --- | --- |
| Coarse to medium | 11.60% | 0.0566% |
| Medium to fine | 15.89% | 0.0565% |

Axial displacement was stable to the precision displayed. Peak stress did not stabilize sufficiently to establish stress convergence. The number of refinement runs satisfies a baseline plus two refinements, but the number of runs alone does not demonstrate convergence.

#### Stress Results and Locations



<img width="605" height="310" alt="image" src="images/image25.png" />





<img width="605" height="308" alt="image" src="images/image26.png" />





<img width="605" height="293" alt="image" src="images/image27.png" />



#### Axial Displacement and Grip-Line Reporting



<img width="605" height="301" alt="image" src="images/image28.png" />



The largest downward axial displacement magnitude was 0.01769 mm. Axial displacement varies across the end section because compression and bending act together; this value is not uniform shortening of the entire section. The earlier UY plot represented transverse displacement rather than axial displacement. I corrected the reporting component to UZ after identifying the member's longitudinal axis.

This isolated-post result does not directly give displacement at the specimen grip line. That requires displacement transfer through the top connection and the rest of the tester. The reported 0.01769 mm is the local post-end axial extreme, not a separately evaluated full-frame grip-line displacement.

#### Factor of Safety

N_yield,fine = Sy / sigma_VM,max = 145 / 2.850 = 50.9

All three runs exceeded the required yield safety factor of 4 under the modeled loads and rigid-end assumption. The fine-mesh result gives a preliminary yield margin of 50.9. Peak-stress convergence was not established, and this calculation does not evaluate column buckling, fastener capacity, or the complete assembly's stability.

#### Bending and Twisting Discussion

The transverse force produces post bending, while the 1,000 N load produces axial compression. The fixed-end stress location is consistent with the bending-moment load path in the isolated-member model. The UZ contour varies across the section, reflecting combined axial deformation and bending. A twist angle or independent warping metric was not extracted, so these effects are not quantified from the axial plot alone.

#### Optimization Pass

I propose adding triangular gussets at the post-to-base connections to reduce rotation under transverse loading. Larger connection plates could distribute forces across more of the extrusion near the restrained-end region. These changes target connection stiffness and load transfer rather than increasing material strength.

Critical stress locations could shift toward gusset ends, plate edges, or fastener holes. These shifts are predictions because the modified assembly was not simulated. Although the modeled yield safety factor exceeded 4, follow-up analysis should verify the stress hot spot and account for actual connection flexibility.

## Floating Bearing Mount Design – Christopher Clade



<img width="624" height="473" alt="image" src="images/image29.png" />



The length was made 60mm so it would extend over the mounting gaps in the frame and the base 40mm to minimize material use. We gave the bearing hole a diameter of 0.375in but according to Machinery’s Handbook, an RC3 class fit needs a +0.0006in clearance, so we changed it to 0.3756in. Then we made the thickness of the mount equal to the diameter of the RC3 class hole and the depth of the mounting hole as half the leadscrew major diameter. The material was picked as the same ASTM A36 Steel used for the motor mounting bracket.

## Bill of Materials and Labor Costs

### Bill of Materials

| Item Number | Quantity | Name | Cost/Item | Purchase Link |
| --- | --- | --- | --- | --- |
| 1 | 2 | Acme Lead Screw, 3/8 – 12, Stainless Steel | $54.54 | <https://www.roton.com/product/acme-stainless-steel-screw-right-59488/> |
| 2 | 2 | Leadscrew nut | $32.18 | <https://www.mcmaster.com/95072A108/> |
| 3 | 2 | Flange | $37.06 | <https://www.mcmaster.com/95082A641/> |
| 4 | 4 | T-Slot Framing: 36.25in | $77.58 | <https://www.mcmaster.com/5537T914/> |
| 5 | 2 | T-Slot Framing: 13.75in | $34.65 | <https://www.mcmaster.com/5537T914/> |
| 6 | 2 | Stepper Motor | $325.76 | <https://www.mcmaster.com/6627T57/> |
| 7 | 2 | Coupler | $72.95 | <https://www.mcmaster.com/3084K53/> |
| 8 | 6 | T-slot connectors | $10.30 | <https://www.mcmaster.com/5537T942/> |
|  |  |  |  |  |
|  |  | Total Cost | $1486.4 |  |

### Labor Cost

| Person | Hours worked | Cost/hour | Cost |
| --- | --- | --- | --- |
| Sami Ali | 12 | 20 | 240 |
| Christopher Clade | 12 | 20 | 240 |
|  |  |  |  |
|  |  | Total cost | $480 |

Total Cost of Project: $1966.40

## Lessons Learned

### Chrstopher Clade –

This assignment taught about lead screw torque and speed requirements and how they are operated in this kind of machine. This project has crippled my time management skills so I have learned that I need to take it more seriously. This is especially the case when working in a group because you have multiple group members time to manage which makes completing a project harder and longer.

### Sami Ali -

I learned to distinguish resultant displacement from a directional displacement component. URES combines movement in all three directions, whereas UX or UZ must be selected according to the component's actual orientation. A negative minimum can represent the greatest downward displacement even when the maximum callout is close to zero.

The top-beam study showed that a result below the required safety factor must be reported even when the setup is uncertain. Difficulties with load placement and local refinement are limitations to investigate, rather than proof that the result is incorrect. I also learned that fixed end faces simplify connection behavior and can change predicted stiffness and local stress.

## Time Spent

A total of approximately 24 hours was spent on this project.

## CAD Files

[All CAD files compiled into one .zip](https://drive.google.com/file/d/1H14ZGuhFg6DNA_kdCttqpXjzF4rNZpUH/view?usp=sharing)
