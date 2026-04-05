### **Part 1: Setting Up the Network Infrastructure**

**1. Create a Virtual Private Cloud (VPC)**

- Navigate to the AWS console and search for **VPC**.
- Select **'Create VPC'** and choose the **'VPC only'** option.
- Provide a name for your VPC (e.g., `test VPC`) and specify an IP address range (e.g., `12.0.0.0/16`).
- Keep the remaining details as default and click **'Create VPC'**.

**2. Create and Attach an Internet Gateway**

- In the VPC dashboard, go to **'Internet Gateway'** on the left-hand menu.
- Click **'Create internet gateway'** and give it a name (e.g., `internet gateway test`).
- After creation, select the new gateway, go to the **'Actions'** menu, and choose **'Attach to VPC'**.
- Select the VPC you created in the previous step and confirm the attachment. This gateway is essential for providing internet access.

**3. Create Public Subnets**

- In the VPC dashboard, select **'Subnets'** and click **'Create subnet'**.
- Choose your VPC from the dropdown list.
- You will create **two subnets** in different availability zones for high availability.
    - **Subnet 1:**
        - **Name:** `test public subnet 1a`.
        - **Availability Zone:** Select one, for instance, `Europe Central 1A`.
        - **IP Range:** `12.0.1.0/24`.
    - **Subnet 2:**
        - Click **'Add new subnet'**.
        - **Name:** `test public subnet 1b`.
        - **Availability Zone:** Select a different one, for instance, `Europe Central 1B`.
        - **IP Range:** `12.0.3.0/24`.
- Click **'Create subnet'** to finalise.

**4. Create and Configure a Route Table**

- In the VPC dashboard, go to **'Route tables'** and click **'Create route table'**.
- Provide a name (e.g., `route table test public`) and select your VPC.
- Once created, associate it with your subnets:
    - Select the new route table and go to the **'Subnet Associations'** tab.
    - Click **'Edit subnet associations'** and select the two public subnets you created.
- Configure a route to the internet:
    - Go to the **'Routes'** tab and click **'Edit routes'**.
    - Click **'Add route'**. Set the **Destination** to `0.0.0.0/0` (for all internet traffic) and the **Target** to the Internet Gateway you created earlier.
    - Click **'Save changes'**.

---

### **Part 2: Configuring Load Balancing**

**5. Create a Target Group**

- Navigate to the **EC2 dashboard** in the AWS console.
- Under **'Load Balancing'** on the left menu, select **'Target Groups'**.
- Click **'Create Target group'**.
    - **Target type:** Choose **'Instances'**.
    - **Name:** Give it a name, such as `Target ec2 Apache`.
    - **VPC:** Select your `test VPC`.
    - Keep the protocol and port defaults (HTTP, Port 80) and click **'Next'**.
- On the next page, you will not register any instances manually, as the Auto Scaling group will handle this. Click **'Create Target group'** to create an empty group. The load balancer will send requests to this group, which will then forward them to the instances.

**6. Create an Application Load Balancer (ALB)**

- In the EC2 dashboard, select **'Load Balancers'** and click **'Create load balancer'**.
- Choose **'Application Load Balancer'**.
    - **Name:** Give it a descriptive name.
    - **Scheme:** Select **'Internet-facing'**.
    - **VPC and Subnets:** Select your `test VPC` and both public subnets.
- **Security Groups:**
    - You need a security group that allows HTTP traffic from the internet.
    - Click **'Create new security group'**.
    - Name the new group (e.g., `ALB Security Group for HTTP`) and select your VPC.
    - Add an inbound rule for **HTTP** on port 80 from source **`0.0.0.0/0`**.
    - Create the security group, then return to the load balancer setup page and assign this new group to the ALB.
- **Listeners and Routing:**
    - For the listener on port 80, set the default action to **forward to** the target group you created in the previous step.
- Review the summary and click **'Create load balancer'**. Wait for its state to become **'active'**.

---

### **Part 3: Creating the Auto Scaling Group**

**7. Create a Launch Template** The Auto Scaling group uses a launch template to know what kind of EC2 instance to create.

- In the EC2 dashboard, go to **'Auto Scaling Groups'** and click **'Create autoscaling group'**.
- Give the group a name. In the **'Launch template'** section, click **'Create a new launch template'**.
    - **Name:** `LT ec2 instances Apache 2`.
    - **AMI:** Choose an Amazon Machine Image, like Ubuntu.
    - **Instance type:** Select an instance type, like `t2.micro`.
    - **Key pair:** Select a key pair for SSH access.
    - **Network settings:** **Do not select a subnet**. The Auto Scaling group will handle this.
    - **Security Groups:** Create and/or select a security group that allows **HTTP (port 80)** and **SSH (port 22)** from anywhere (`0.0.0.0/0`).
    - **Advanced details:**
        - Enable **'Auto-assign public IP'**.
        - Scroll down to **'User data'** and insert a script to automatically install a web server like Apache upon launch. This script can also be used to display the instance's hostname on a simple web page.
- Click **'Create launch template'**.

**8. Configure and Create the Auto Scaling Group**

- Return to the **'Create autoscaling group'** page.
- Select the launch template you just created. Click **'Next'**.
- **Network:**
    - Choose your `test VPC`.
    - Select both of your public subnets. Click **'Next'**.
- **Load Balancing:**
    - Select **'Attach to an existing load balancer'** and choose the target group you created earlier.
    - Enable **'ELB health checks'** and set the grace period (e.g., 20 seconds for the demo). Click **'Next'**.
- **Group Size and Scaling:**
    - Define the capacity: **Desired: 2, Minimum: 1, Maximum: 3**. This means the group will aim to always have two instances running, will not go below one, and will not exceed three.
    - Skip scaling policies for this demonstration. Click **'Next'**.
- Proceed through the 'Notifications' and 'Tags' pages, then review your settings and click **'Create autoscaling group'**.

### **Part 4: Verification and Testing**

**9. Verify Instance Launch**

- Once created, the Auto Scaling group will automatically start provisioning instances to meet the **desired capacity of 2**.
- Go to the EC2 **'Instances'** dashboard. You will see two new instances in a 'pending' or 'running' state.

**10. Test the Load Balancer**

- Once the instances pass their status checks, go to the **'Load Balancers'** page.
- Copy the **DNS name** of your load balancer and paste it into a web browser.
- You should see the web page served by one of the EC2 instances. If you refresh the page multiple times, the IP address displayed should change as the load balancer routes traffic between the two instances.

**11. Test Auto Scaling**

- Go back to the EC2 **'Instances'** dashboard and manually **terminate** one of the two running instances.
- The Auto Scaling group will detect that one instance is unhealthy or terminated.
- Within a few minutes, it will automatically launch a **new instance** to replace the terminated one, ensuring the desired capacity of two is maintained. This demonstrates the high availability benefit of auto-scaling.