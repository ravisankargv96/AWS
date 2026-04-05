Of course. Here are the `draw.io` XML codes for each part of the architecture we have discussed. You can copy and paste each block of code into `draw.io` by going to **File > Import From > XML**.

---

### **Part 1: Setting Up the Network Infrastructure**

This diagram illustrates the initial network setup, including the VPC, an Internet Gateway for internet access, two public subnets for high availability, and a route table to direct traffic.

```
<mxfile host="app.diagrams.net" modified="2024-05-21T10:20:15.021Z" agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" etag="qQ8lI6YJ-r5q2hU3u-Vz" version="24.4.4" type="device">
  <diagram name="Page-1" id="G68lX2K1J04t-k3d-m-Y">
    <mxGraphModel dx="1434" dy="754" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="B3HqVp1M73s72X7YkP4D-1" value="AWS Cloud" style="swimlane;startSize=23;html=1;fontFamily=Helvetica;fontSize=14;" parent="1" vertex="1">
          <mxGeometry x="40" y="40" width="760" height="520" as="geometry" />
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-2" value="&lt;b&gt;VPC: test VPC&lt;/b&gt;&lt;br&gt;12.0.0.0/16" style="shape=mxgraph.aws4.vpc;fillColor=#F5F5F5;fontColor=#232F3E;strokeColor=#232F3E;verticalLabelPosition=bottom;verticalAlign=top;align=left;spacingLeft=5;" parent="B3HqVp1M73s72X7YkP4D-1" vertex="1">
          <mxGeometry x="30" y="53" width="700" height="447" as="geometry" />
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-3" value="&lt;b&gt;Internet Gateway&lt;/b&gt;&lt;br&gt;internet gateway test" style="shape=mxgraph.aws4.internet_gateway;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;" parent="B3HqVp1M73s72X7YkP4D-1" vertex="1">
          <mxGeometry x="370" y="500" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-7" value="Availability Zone A&lt;br&gt;Europe Central 1A" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;" parent="B3HqVp1M73s72X7YkP4D-2" vertex="1">
          <mxGeometry x="30" y="107" width="310" height="230" as="geometry" />
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-11" value="&lt;b&gt;Public Subnet 1a&lt;/b&gt;&lt;br&gt;12.0.1.0/24" style="shape=mxgraph.aws4.subnet_public;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=left;verticalAlign=top;spacingTop=5;spacingLeft=5;" parent="B3HqVp1M73s72X7YkP4D-7" vertex="1">
          <mxGeometry x="20" y="40" width="270" height="150" as="geometry" />
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-12" value="Availability Zone B&lt;br&gt;Europe Central 1B" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;" parent="B3HqVp1M73s72X7YkP4D-2" vertex="1">
          <mxGeometry x="360" y="107" width="310" height="230" as="geometry" />
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-13" value="&lt;b&gt;Public Subnet 1b&lt;/b&gt;&lt;br&gt;12.0.3.0/24" style="shape=mxgraph.aws4.subnet_public;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=left;verticalAlign=top;spacingTop=5;spacingLeft=5;" parent="B3HqVp1M73s72X7YkP4D-12" vertex="1">
          <mxGeometry x="20" y="40" width="270" height="150" as="geometry" />
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-14" value="&lt;b&gt;Route Table&lt;/b&gt;&lt;br&gt;route table test public" style="shape=mxgraph.aws4.route_table;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;" parent="B3HqVp1M73s72X7YkP4D-2" vertex="1">
          <mxGeometry x="312" y="387" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-16" value="Associates" style="endArrow=none;html=1;rounded=0;dashed=1;" parent="B3HqVp1M73s72X7YkP4D-2" source="B3HqVp1M73s72X7YkP4D-11" target="B3HqVp1M73s72X7YkP4D-14" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="185" y="317" as="sourcePoint" />
            <mxPoint x="235" y="267" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-17" value="Associates" style="endArrow=none;html=1;rounded=0;dashed=1;" parent="B3HqVp1M73s72X7YkP4D-2" source="B3HqVp1M73s72X7YkP4D-14" target="B3HqVp1M73s72X7YkP4D-13" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="327" as="sourcePoint" />
            <mxPoint x="525" y="327" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-18" value="Attachment" style="endArrow=none;html=1;rounded=0;strokeWidth=2;" parent="B3HqVp1M73s72X7YkP4D-1" source="B3HqVp1M73s72X7YkP4D-2" target="B3HqVp1M73s72X7YkP4D-3" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="360" as="sourcePoint" />
            <mxPoint x="410" y="310" as="targetPoint" />
            <Array as="points">
              <mxPoint x="230" y="530" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="B3HqVp1M73s72X7YkP4D-19" value="Route: 0.0.0.0/0" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="1" source="B3HqVp1M73s72X7YkP4D-14" target="B3HqVp1M73s72X7YkP4D-3" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="380" y="520" as="sourcePoint" />
            <mxPoint x="430" y="470" as="targetPoint" />
          </mxGeometry>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

---

### **Part 2: Configuring Load Balancing**

This diagram adds the Application Load Balancer (ALB) and its Target Group to the network. The ALB is internet-facing and resides in the public subnets. It is configured to forward traffic to the target group, which is currently empty because the EC2 instances have not yet been created.

```
<mxfile host="app.diagrams.net" modified="2024-05-21T10:35:10.596Z" agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" etag="qV8E1GqWw7u4nCgQ03v-" version="24.4.4" type="device">
  <diagram name="Page-1" id="g5nO0WnB-6u_sL6s_UqZ">
    <mxGraphModel dx="1434" dy="754" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-1" value="AWS Cloud" style="swimlane;startSize=23;html=1;fontFamily=Helvetica;fontSize=14;" parent="1" vertex="1">
          <mxGeometry x="40" y="40" width="760" height="600" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-2" value="&lt;b&gt;VPC: test VPC&lt;/b&gt;&lt;br&gt;12.0.0.0/16" style="shape=mxgraph.aws4.vpc;fillColor=#F5F5F5;fontColor=#232F3E;strokeColor=#232F3E;verticalLabelPosition=bottom;verticalAlign=top;align=left;spacingLeft=5;" parent="uE2k4F7U4-7K9FmH1z5b-1" vertex="1">
          <mxGeometry x="30" y="53" width="700" height="527" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-3" value="&lt;b&gt;Internet Gateway&lt;/b&gt;&lt;br&gt;internet gateway test" style="shape=mxgraph.aws4.internet_gateway;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;" parent="uE2k4F7U4-7K9FmH1z5b-1" vertex="1">
          <mxGeometry x="370" y="580" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-7" value="Availability Zone A&lt;br&gt;Europe Central 1A" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;" parent="uE2k4F7U4-7K9FmH1z5b-2" vertex="1">
          <mxGeometry x="30" y="57" width="310" height="230" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-11" value="&lt;b&gt;Public Subnet 1a&lt;/b&gt;&lt;br&gt;12.0.1.0/24" style="shape=mxgraph.aws4.subnet_public;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=left;verticalAlign=top;spacingTop=5;spacingLeft=5;" parent="uE2k4F7U4-7K9FmH1z5b-7" vertex="1">
          <mxGeometry x="20" y="40" width="270" height="150" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-12" value="Availability Zone B&lt;br&gt;Europe Central 1B" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;" parent="uE2k4F7U4-7K9FmH1z5b-2" vertex="1">
          <mxGeometry x="360" y="57" width="310" height="230" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-13" value="&lt;b&gt;Public Subnet 1b&lt;/b&gt;&lt;br&gt;12.0.3.0/24" style="shape=mxgraph.aws4.subnet_public;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=left;verticalAlign=top;spacingTop=5;spacingLeft=5;" parent="uE2k4F7U4-7K9FmH1z5b-12" vertex="1">
          <mxGeometry x="20" y="40" width="270" height="150" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-14" value="&lt;b&gt;Route Table&lt;/b&gt;&lt;br&gt;route table test public" style="shape=mxgraph.aws4.route_table;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;" parent="uE2k4F7U4-7K9FmH1z5b-2" vertex="1">
          <mxGeometry x="312" y="467" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-16" value="Associates" style="endArrow=none;html=1;rounded=0;dashed=1;" parent="uE2k4F7U4-7K9FmH1z5b-2" source="uE2k4F7U4-7K9FmH1z5b-11" target="uE2k4F7U4-7K9FmH1z5b-14" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="185" y="267" as="sourcePoint" />
            <mxPoint x="235" y="217" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-17" value="Associates" style="endArrow=none;html=1;rounded=0;dashed=1;" parent="uE2k4F7U4-7K9FmH1z5b-2" source="uE2k4F7U4-7K9FmH1z5b-14" target="uE2k4F7U4-7K9FmH1z5b-13" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="277" as="sourcePoint" />
            <mxPoint x="525" y="277" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-18" value="Attachment" style="endArrow=none;html=1;rounded=0;strokeWidth=2;" parent="uE2k4F7U4-7K9FmH1z5b-1" source="uE2k4F7U4-7K9FmH1z5b-2" target="uE2k4F7U4-7K9FmH1z5b-3" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="440" as="sourcePoint" />
            <mxPoint x="410" y="390" as="targetPoint" />
            <Array as="points">
              <mxPoint x="230" y="610" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-19" value="Route: 0.0.0.0/0" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="1" source="uE2k4F7U4-7K9FmH1z5b-14" target="uE2k4F7U4-7K9FmH1z5b-3" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="380" y="600" as="sourcePoint" />
            <mxPoint x="430" y="550" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-20" value="&lt;b&gt;Application Load Balancer&lt;/b&gt;" style="shape=mxgraph.aws4.application_load_balancer;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="uE2k4F7U4-7K9FmH1z5b-2" vertex="1">
          <mxGeometry x="312" y="307" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-21" value="User traffic" style="shape=singleArrow;direction=west;whiteSpace=wrap;html=1;arrowWidth=0.4;arrowSize=0.4;strokeWidth=2;" parent="1" vertex="1">
          <mxGeometry x="500" y="377" width="130" height="40" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-23" value="&lt;b&gt;Target Group&lt;/b&gt;&lt;br&gt;Target ec2 Apache" style="shape=mxgraph.aws4.target_group;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="uE2k4F7U4-7K9FmH1z5b-2" vertex="1">
          <mxGeometry x="312" y="167" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="uE2k4F7U4-7K9FmH1z5b-24" value="Listener forwards traffic" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="uE2k4F7U4-7K9FmH1z5b-2" source="uE2k4F7U4-7K9FmH1z5b-20" target="uE2k4F7U4-7K9FmH1z5b-23" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="307" as="sourcePoint" />
            <mxPoint x="360" y="243" as="targetPoint" />
          </mxGeometry>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

---

### **Part 3: Creating the Auto Scaling Group**

This diagram shows the complete, healthy architecture. The Auto Scaling Group (ASG) uses a Launch Template to create EC2 instances. The ASG is configured with a desired capacity of two instances, which it places in the public subnets. These instances are automatically registered with the Target Group, allowing the ALB to distribute traffic to them.

```
<mxfile host="app.diagrams.net" modified="2024-05-21T10:48:38.932Z" agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" etag="rWc57n4mH2wB5T4i4z-M" version="24.4.4" type="device">
  <diagram name="Page-1" id="mJ2gq10582d9v755yDSO">
    <mxGraphModel dx="1434" dy="754" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-1" value="AWS Cloud" style="swimlane;startSize=23;html=1;fontFamily=Helvetica;fontSize=14;" parent="1" vertex="1">
          <mxGeometry x="40" y="40" width="760" height="600" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-2" value="&lt;b&gt;VPC: test VPC&lt;/b&gt;&lt;br&gt;12.0.0.0/16" style="shape=mxgraph.aws4.vpc;fillColor=#F5F5F5;fontColor=#232F3E;strokeColor=#232F3E;verticalLabelPosition=bottom;verticalAlign=top;align=left;spacingLeft=5;" parent="r-uG-JvO3eI3N5vD_Q9j-1" vertex="1">
          <mxGeometry x="30" y="53" width="700" height="527" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-3" value="&lt;b&gt;Internet Gateway&lt;/b&gt;&lt;br&gt;internet gateway test" style="shape=mxgraph.aws4.internet_gateway;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;" parent="r-uG-JvO3eI3N5vD_Q9j-1" vertex="1">
          <mxGeometry x="370" y="580" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-4" value="Availability Zone A&lt;br&gt;Europe Central 1A" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;" parent="r-uG-JvO3eI3N5vD_Q9j-2" vertex="1">
          <mxGeometry x="30" y="57" width="310" height="230" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-5" value="&lt;b&gt;Public Subnet 1a&lt;/b&gt;&lt;br&gt;12.0.1.0/24" style="shape=mxgraph.aws4.subnet_public;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=left;verticalAlign=top;spacingTop=5;spacingLeft=5;" parent="r-uG-JvO3eI3N5vD_Q9j-4" vertex="1">
          <mxGeometry x="20" y="40" width="270" height="150" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-6" value="&lt;b&gt;EC2 Instance&lt;/b&gt;&lt;br&gt;12.0.1.245" style="shape=mxgraph.aws4.ec2;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="r-uG-JvO3eI3N5vD_Q9j-5" vertex="1">
          <mxGeometry x="102" y="42" width="66" height="66" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-7" value="Availability Zone B&lt;br&gt;Europe Central 1B" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;" parent="r-uG-JvO3eI3N5vD_Q9j-2" vertex="1">
          <mxGeometry x="360" y="57" width="310" height="230" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-8" value="&lt;b&gt;Public Subnet 1b&lt;/b&gt;&lt;br&gt;12.0.3.0/24" style="shape=mxgraph.aws4.subnet_public;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=left;verticalAlign=top;spacingTop=5;spacingLeft=5;" parent="r-uG-JvO3eI3N5vD_Q9j-7" vertex="1">
          <mxGeometry x="20" y="40" width="270" height="150" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-9" value="&lt;b&gt;EC2 Instance&lt;/b&gt;&lt;br&gt;12.0.3.127" style="shape=mxgraph.aws4.ec2;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="r-uG-JvO3eI3N5vD_Q9j-8" vertex="1">
          <mxGeometry x="102" y="42" width="66" height="66" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-10" value="&lt;b&gt;Route Table&lt;/b&gt;&lt;br&gt;route table test public" style="shape=mxgraph.aws4.route_table;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;" parent="r-uG-JvO3eI3N5vD_Q9j-2" vertex="1">
          <mxGeometry x="312" y="467" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-11" value="Attachment" style="endArrow=none;html=1;rounded=0;strokeWidth=2;" parent="r-uG-JvO3eI3N5vD_Q9j-1" source="r-uG-JvO3eI3N5vD_Q9j-2" target="r-uG-JvO3eI3N5vD_Q9j-3" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="440" as="sourcePoint" />
            <mxPoint x="410" y="390" as="targetPoint" />
            <Array as="points">
              <mxPoint x="230" y="610" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-12" value="Route: 0.0.0.0/0" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="1" source="r-uG-JvO3eI3N5vD_Q9j-10" target="r-uG-JvO3eI3N5vD_Q9j-3" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="380" y="600" as="sourcePoint" />
            <mxPoint x="430" y="550" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-13" value="&lt;b&gt;Application Load Balancer&lt;/b&gt;" style="shape=mxgraph.aws4.application_load_balancer;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="r-uG-JvO3eI3N5vD_Q9j-2" vertex="1">
          <mxGeometry x="312" y="307" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-14" value="User traffic" style="shape=singleArrow;direction=west;whiteSpace=wrap;html=1;arrowWidth=0.4;arrowSize=0.4;strokeWidth=2;" parent="1" vertex="1">
          <mxGeometry x="500" y="377" width="130" height="40" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-15" value="&lt;b&gt;Target Group&lt;/b&gt;&lt;br&gt;Target ec2 Apache" style="shape=mxgraph.aws4.target_group;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="r-uG-JvO3eI3N5vD_Q9j-2" vertex="1">
          <mxGeometry x="312" y="217" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-16" value="Listener forwards traffic" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="r-uG-JvO3eI3N5vD_Q9j-2" source="r-uG-JvO3eI3N5vD_Q9j-13" target="r-uG-JvO3eI3N5vD_Q9j-15" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="307" as="sourcePoint" />
            <mxPoint x="360" y="243" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-17" value="Registers targets" style="endArrow=classic;html=1;rounded=0;dashed=1;" parent="r-uG-JvO3eI3N5vD_Q9j-2" source="r-uG-JvO3eI3N5vD_Q9j-15" target="r-uG-JvO3eI3N5vD_Q9j-6" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="320" y="217" as="sourcePoint" />
            <mxPoint x="208" y="160" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-18" value="Registers targets" style="endArrow=classic;html=1;rounded=0;dashed=1;" parent="r-uG-JvO3eI3N5vD_Q9j-2" source="r-uG-JvO3eI3N5vD_Q9j-15" target="r-uG-JvO3eI3N5vD_Q9j-9" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="380" y="227" as="sourcePoint" />
            <mxPoint x="495" y="160" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-19" value="&lt;b&gt;EC2 Auto Scaling Group&lt;/b&gt;&lt;br&gt;Desired: 2 | Min: 1 | Max: 3" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;strokeColor=#D79B00;" parent="r-uG-JvO3eI3N5vD_Q9j-2" vertex="1">
          <mxGeometry x="30" y="47" width="640" height="150" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-20" value="&lt;b&gt;Launch Template&lt;/b&gt;&lt;br&gt;LT ec2 instances Apache 2" style="shape=mxgraph.aws4.document;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="r-uG-JvO3eI3N5vD_Q9j-2" vertex="1">
          <mxGeometry x="40" y="387" width="66" height="66" as="geometry" />
        </mxCell>
        <mxCell id="r-uG-JvO3eI3N5vD_Q9j-21" value="Uses" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="r-uG-JvO3eI3N5vD_Q9j-2" source="r-uG-JvO3eI3N5vD_Q9j-19" target="r-uG-JvO3eI3N5vD_Q9j-20" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="80" y="207" as="sourcePoint" />
            <mxPoint x="83" y="377" as="targetPoint" />
          </mxGeometry>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```

---

### **Part 4: Verification and Testing (Auto Scaling in Action)**

This final diagram demonstrates the self-healing capability of the Auto Scaling Group. One instance has been manually terminated, becoming unhealthy. The ASG detects this, automatically provisions a new replacement instance (shown as 'pending'), and works to restore the desired capacity of two healthy instances.

```
<mxfile host="app.diagrams.net" modified="2024-05-21T10:59:02.193Z" agent="Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0.0.0 Safari/537.36" etag="rWv_qT1i7l_V3qD3s64I" version="24.4.4" type="device">
  <diagram name="Page-1" id="T2wGk8tL8Y5nE5Gk1X-G">
    <mxGraphModel dx="1434" dy="754" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="827" pageHeight="1169" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-1" value="AWS Cloud" style="swimlane;startSize=23;html=1;fontFamily=Helvetica;fontSize=14;" parent="1" vertex="1">
          <mxGeometry x="40" y="40" width="760" height="600" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-2" value="&lt;b&gt;VPC: test VPC&lt;/b&gt;&lt;br&gt;12.0.0.0/16" style="shape=mxgraph.aws4.vpc;fillColor=#F5F5F5;fontColor=#232F3E;strokeColor=#232F3E;verticalLabelPosition=bottom;verticalAlign=top;align=left;spacingLeft=5;" parent="I3_mYmP6u5Q-hB1PqUeF-1" vertex="1">
          <mxGeometry x="30" y="53" width="700" height="527" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-3" value="&lt;b&gt;Internet Gateway&lt;/b&gt;&lt;br&gt;internet gateway test" style="shape=mxgraph.aws4.internet_gateway;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;" parent="I3_mYmP6u5Q-hB1PqUeF-1" vertex="1">
          <mxGeometry x="370" y="580" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-4" value="Availability Zone A&lt;br&gt;Europe Central 1A" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;" parent="I3_mYmP6u5Q-hB1PqUeF-2" vertex="1">
          <mxGeometry x="30" y="57" width="310" height="230" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-5" value="&lt;b&gt;Public Subnet 1a&lt;/b&gt;&lt;br&gt;12.0.1.0/24" style="shape=mxgraph.aws4.subnet_public;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=left;verticalAlign=top;spacingTop=5;spacingLeft=5;" parent="I3_mYmP6u5Q-hB1PqUeF-4" vertex="1">
          <mxGeometry x="20" y="40" width="270" height="150" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-6" value="&lt;b&gt;EC2 Instance&lt;/b&gt;&lt;br&gt;Terminated" style="shape=mxgraph.aws4.ec2;html=1;dashed=1;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#D13212;strokeColor=#D13212;" parent="I3_mYmP6u5Q-hB1PqUeF-5" vertex="1">
          <mxGeometry x="42" y="42" width="66" height="66" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-7" value="Availability Zone B&lt;br&gt;Europe Central 1B" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;" parent="I3_mYmP6u5Q-hB1PqUeF-2" vertex="1">
          <mxGeometry x="360" y="57" width="310" height="230" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-8" value="&lt;b&gt;Public Subnet 1b&lt;/b&gt;&lt;br&gt;12.0.3.0/24" style="shape=mxgraph.aws4.subnet_public;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=left;verticalAlign=top;spacingTop=5;spacingLeft=5;" parent="I3_mYmP6u5Q-hB1PqUeF-7" vertex="1">
          <mxGeometry x="20" y="40" width="270" height="150" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-9" value="&lt;b&gt;EC2 Instance&lt;/b&gt;&lt;br&gt;Healthy" style="shape=mxgraph.aws4.ec2;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="I3_mYmP6u5Q-hB1PqUeF-8" vertex="1">
          <mxGeometry x="102" y="42" width="66" height="66" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-10" value="&lt;b&gt;Route Table&lt;/b&gt;&lt;br&gt;route table test public" style="shape=mxgraph.aws4.route_table;html=1;fontColor=#232F3E;strokeColor=#232F3E;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;" parent="I3_mYmP6u5Q-hB1PqUeF-2" vertex="1">
          <mxGeometry x="312" y="467" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-11" value="Attachment" style="endArrow=none;html=1;rounded=0;strokeWidth=2;" parent="I3_mYmP6u5Q-hB1PqUeF-1" source="I3_mYmP6u5Q-hB1PqUeF-2" target="I3_mYmP6u5Q-hB1PqUeF-3" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="440" as="sourcePoint" />
            <mxPoint x="410" y="390" as="targetPoint" />
            <Array as="points">
              <mxPoint x="230" y="610" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-12" value="Route: 0.0.0.0/0" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="1" source="I3_mYmP6u5Q-hB1PqUeF-10" target="I3_mYmP6u5Q-hB1PqUeF-3" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="380" y="600" as="sourcePoint" />
            <mxPoint x="430" y="550" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-13" value="&lt;b&gt;Application Load Balancer&lt;/b&gt;" style="shape=mxgraph.aws4.application_load_balancer;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="I3_mYmP6u5Q-hB1PqUeF-2" vertex="1">
          <mxGeometry x="312" y="307" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-14" value="User traffic" style="shape=singleArrow;direction=west;whiteSpace=wrap;html=1;arrowWidth=0.4;arrowSize=0.4;strokeWidth=2;" parent="1" vertex="1">
          <mxGeometry x="500" y="377" width="130" height="40" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-15" value="&lt;b&gt;Target Group&lt;/b&gt;&lt;br&gt;Target ec2 Apache" style="shape=mxgraph.aws4.target_group;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="I3_mYmP6u5Q-hB1PqUeF-2" vertex="1">
          <mxGeometry x="312" y="217" width="76" height="66" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-16" value="Listener forwards traffic" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="I3_mYmP6u5Q-hB1PqUeF-2" source="I3_mYmP6u5Q-hB1PqUeF-13" target="I3_mYmP6u5Q-hB1PqUeF-15" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="360" y="307" as="sourcePoint" />
            <mxPoint x="360" y="243" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-18" value="Registers targets" style="endArrow=classic;html=1;rounded=0;dashed=1;" parent="I3_mYmP6u5Q-hB1PqUeF-2" source="I3_mYmP6u5Q-hB1PqUeF-15" target="I3_mYmP6u5Q-hB1PqUeF-9" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="380" y="227" as="sourcePoint" />
            <mxPoint x="495" y="160" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-19" value="&lt;b&gt;EC2 Auto Scaling Group&lt;/b&gt;&lt;br&gt;Desired: 2 | Min: 1 | Max: 3" style="rounded=0;whiteSpace=wrap;html=1;dashed=1;dashPattern=8 8;fillColor=none;strokeColor=#D79B00;" parent="I3_mYmP6u5Q-hB1PqUeF-2" vertex="1">
          <mxGeometry x="30" y="47" width="640" height="150" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-20" value="&lt;b&gt;Launch Template&lt;/b&gt;&lt;br&gt;LT ec2 instances Apache 2" style="shape=mxgraph.aws4.document;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;" parent="I3_mYmP6u5Q-hB1PqUeF-2" vertex="1">
          <mxGeometry x="40" y="387" width="66" height="66" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-21" value="Uses" style="endArrow=classic;html=1;rounded=0;strokeWidth=2;" parent="I3_mYmP6u5Q-hB1PqUeF-2" source="I3_mYmP6u5Q-hB1PqUeF-19" target="I3_mYmP6u5Q-hB1PqUeF-20" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="80" y="207" as="sourcePoint" />
            <mxPoint x="83" y="377" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-22" value="&lt;b&gt;EC2 Instance&lt;/b&gt;&lt;br&gt;Pending" style="shape=mxgraph.aws4.ec2;html=1;dashed=0;align=center;verticalAlign=bottom;spacingBottom=5;fontColor=#232F3E;strokeColor=#232F3E;fillColor=#FFE6CC;strokeColor=#D79B00;" parent="I3_mYmP6u5Q-hB1PqUeF-5" vertex="1">
          <mxGeometry x="162" y="42" width="66" height="66" as="geometry" />
        </mxCell>
        <mxCell id="I3_mYmP6u5Q-hB1PqUeF-23" value="Detects failure and launches replacement" style="shape=flexArrow;endArrow=classic;startArrow=classic;html=1;rounded=0;" parent="I3_mYmP6u5Q-hB1PqUeF-2" source="I3_mYmP6u5Q-hB1PqUeF-19" target="I3_mYmP6u5Q-hB1PqUeF-22" edge="1">
          <mxGeometry width="50" height="50" relative="1" as="geometry">
            <mxPoint x="290" y="57" as="sourcePoint" />
            <mxPoint x="248" y="145" as="targetPoint" />
          </mxGeometry>
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
```



Of course. I understand you're looking for a more visually appealing representation of the architecture diagrams than the raw XML code. Let's recreate these using a clear, text-based format that illustrates the flow and components at each stage of the setup.

These diagrams are written in Mermaid syntax, which is a standard way to generate diagrams from text. You can paste this code into a compatible online editor or viewer to see the visual output.

---

### **Part 1: Setting Up the Network Infrastructure**

This first diagram shows the foundational network components. We create a **Virtual Private Cloud (VPC)** to isolate our resources. Inside the VPC, we establish two **Public Subnets** in different Availability Zones for high availability. To provide internet access, an **Internet Gateway** is created and attached to the VPC. Finally, a **Route Table** is configured to direct internet-bound traffic (`0.0.0.0/0`) from the subnets to the Internet Gateway.

```
graph TD
    subgraph AWS Cloud
        subgraph VPC [VPC: test VPC]
            direction LR
            subgraph AZ_A [Availability Zone A]
                SubnetA[Public Subnet 1a]
            end
            subgraph AZ_B [Availability Zone B]
                SubnetB[Public Subnet 1b]
            end

            RT[Route Table]
            SubnetA -- associates --> RT
            SubnetB -- associates --> RT
        end

        IGW[Internet Gateway]
        VPC -- attached --> IGW
        RT -- route: 0.0.0.0/0 --> IGW
    end

    Internet([Internet]) --> IGW
```

---

### **Part 2: Configuring Load Balancing**

Building on the network foundation, this diagram introduces the load balancing components. An **Application Load Balancer (ALB)** is placed in the public subnets to receive incoming traffic from the internet. The ALB has a listener that forwards requests to a **Target Group**. At this stage, the Target Group is empty because the EC2 instances that will serve the traffic have not been created yet; they will be managed by the Auto Scaling group later.

```
graph TD
    subgraph AWS Cloud
        subgraph VPC [VPC: test VPC]
            direction LR
            ALB[Application Load Balancer]
            TG[Target Group: Target ec2 Apache]

            ALB -- forwards traffic --> TG

            subgraph AZ_A [Availability Zone A]
                SubnetA[Public Subnet 1a]
            end
            subgraph AZ_B [Availability Zone B]
                SubnetB[Public Subnet 1b]
            end
        end
        IGW[Internet Gateway]
    end

    User([User Traffic]) --> ALB
```

---

### **Part 3: Creating the Auto Scaling Group (Complete Architecture)**

This diagram illustrates the complete, healthy architecture. An **EC2 Auto Scaling Group** is created, which uses a **Launch Template** to define the configuration of the instances it creates, including the AMI, instance type, security groups, and a startup script (user data). The Auto Scaling group is configured with a desired capacity of two instances. It automatically launches these instances across the public subnets and registers them with the Target Group, allowing the ALB to distribute traffic to them effectively.

```
graph TD
    subgraph AWS Cloud
        subgraph VPC [VPC: test VPC]
            ALB[Application Load Balancer] --> TG[Target Group]

            subgraph ASG [Auto Scaling Group <br> Desired: 2, Min: 1, Max: 3]
                direction LR
                subgraph AZ_A [Availability Zone A]
                    EC2_A[EC2 Instance]
                end
                subgraph AZ_B [Availability Zone B]
                    EC2_B[EC2 Instance]
                end
            end

            TG -- registers --> EC2_A
            TG -- registers --> EC2_B

            LT[Launch Template]
            ASG -. uses .-> LT
        end
    end

    User([User Traffic]) --> ALB
```

---

### **Part 4: Verification and Testing (Auto Scaling in Action)**

This final diagram demonstrates the self-healing capability of the architecture. One of the EC2 instances has been manually **terminated**. The Auto Scaling group detects that an instance is unhealthy or missing, falling below its desired capacity of two. In response, it automatically begins launching a **new replacement instance** using the Launch Template to restore the desired count and maintain application availability.

```
graph TD
    subgraph AWS Cloud
        subgraph VPC [VPC: test VPC]
            ALB[Application Load Balancer] --> TG[Target Group]

            subgraph ASG [Auto Scaling Group <br> Self-Healing in Progress]
                direction LR
                subgraph AZ_A [Availability Zone A]
                    EC2_A_Terminated[EC2 Instance <br> Status: Terminated]
                    style EC2_A_Terminated fill:#ff9999,stroke:#333,stroke-width:2px
                    EC2_C_Pending[EC2 Instance <br> Status: Pending]
                    style EC2_C_Pending fill:#ffe6cc,stroke:#d79b00,stroke-width:2px
                end
                subgraph AZ_B [Availability Zone B]
                    EC2_B[EC2 Instance <br> Status: Healthy]
                    style EC2_B fill:#cce5ff,stroke:#333,stroke-width:2px
                end
            end

            ASG -- launches replacement --> EC2_C_Pending
            TG -- health check fails --> EC2_A_Terminated
            TG -- registers --> EC2_B
        end
    end

    User([User Traffic]) --> ALB
```