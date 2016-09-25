In order bring voice control to your Salesforce world via this Amazon Echo Skill you will need...

- **Salesforce Login**. It is recommended you get familiar with this process through a free [Salesforce Developer Edition account](https://developer.salesforce.com/signup). The org you use will contain the Salesforce Flows that drive the conversations and capabilities you configure.

- **Amazon Login** You can use your personal Amazon login, however you will need to connect this login with Amazon's [EC2](https://aws.amazon.com/ec2/) and [Developer services](http://dev.amazonappservices.com/). You may want to signup to Amazon with a developer email if you want to keep the two separate.

- **Amazon Echo Device** You will of course want to ideally experience this integration through an actual [Amazon Echo](https://www.amazon.com/Amazon-Echo-Bluetooth-Speaker-with-WiFi-Alexa/dp/B00X4WHP5E) device! However if that is not possible or you do not have one yet, it is possible to complete this configuration and **test through speaking through your computer** using [EchoSim](https://echosim.io/welcome). Once your up and running you can easily connect your Amazon Echo device to the Amazon account you used here.

**IMPORTANT NOTE:** This skill is not currently listed on the **Amazon Skill Marketplace**. The steps included here are purely to allow you to try out the sample code shared in this repository as an Amazon Skill Developer. You do not need to have development coding skills, but the ability to follow technical steps is required. You take on full responsibility for the use of this sample code with your Salesforce org.

Salesforce Configuration
------------------------

1. **Login** to your **Salesforce org** as an Administrator

2. Create a **Connected App** (in Setup under Apps).
 
    2.1. Enter any appropriate **Connected App Name**, **API Name** and **Contact Email**.

    2.1. Select the **Enable OAuth Settings** checkbox

    2.2. Enter the following in the **Callback Url** field 

        http://localhost:3000/oauth/_callback

    2.3. Select for the **Available OAuth Scopes** following

        Access and manage your data
        Access your basic information
        Perform requests on your behalf at anytime

    2.4. Save and note down the values of the **Consumer Key** and **Consumer Secret** fields for later

3. Deploy the sample Flows. 

    * Deploy the [example Sample Visual Flows](https://github.com/financialforcedev/alexa-salesforce-flow-skill-examples) and return to these steps to continue.

Deploying the NodeJS Code
-------------------------

Setting up your Amazon Alexa Skill
----------------------------------


