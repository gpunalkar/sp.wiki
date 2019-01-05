Now that you have a grasp on Update Sets, let’s start down the path of working with Service Portal. The first skill to master with Service Portal is incorporating corporate branding into the stock Service Portal. Incorporating corporate branding is usually accomplished by imitating an existing website or by implementing styles provided in a corporate style guide.  In this exercise, we will use the Service Portal Branding Editor to establish the base of our portal's styles.

Here are a couple assets to get you started.  Just open the link and drag the images to your desktop or a folder for later.  The logo is white so it may appear as a blank page but trust me, the image is there:

CodeCreative Logo.png

CodeCreative Stock Hero Image Sample.jpeg

Execute
1. Navigate to https://developer.servicenow.com/ and open your Developer instance

2. Login to your instance

3. Verify that you have selected the Update Set from Exercise 1

4. In the Filter Navigator, find and open Service Portal > Service Portal Configuration

- Note: This will open a second tab and display a Service Portal used to configure other Service Portals (yes, you read that correctly)

5. Click the “Branding Editor” link

- Note: You should now see a tool that displays the stock Service Portal in the right hand frame and a configuration menu in the left hand frame

- Note: In the next steps we will begin configuring the basic look and feel of the portal. I will be using Code Creative as an example client but feel free to choose any organizational website to imitate.

6. Open a new browser tab and navigate to https://codecreative.io 

7. Drag the website’s logo image from the homepage to a folder on your computer

- Note: For some sites you may have to do an image search or have the organization provide you with the logo but usually you can find what you need on your own.

8. Find a banner image to use and drag it to a folder on your computer as well.  A good banner image should ideally be at least 1500px wide and roughly half as tall.

9. Using your web inspector, take note of the following properties:

- Header / Navbar background color (#69bd45)

- Header / Navbar link color (#FFF)

- Header / Navbar link hover color (#FFF)

- Page background color (Service Portal Default)

- Primary brand color (#69bd45)

- Button colors (#616161 for Default button)

- Text color (#616161)

- Alternate / special colors, colors used to indicate:

- Success (Service Portal Default)

- Error (Service Portal Default)

- Warning (Service Portal Default)

- Muted or secondary text (#888)

- Body Links (#69bd45)

- Note: You may or may not find colors for the alternate section. If not, you will have to figure out colors that work with the theme or use the default when appropriate

10. Open the browser tab with the Service Portal Configuration page

11. On the Quick Setup tab, update the following:

- Logo

- Logo left and top padding as needed

- Background Image

- Tag Line Color to fit the background image selected

- Homepage background color to the Page background color above

12. On the Theme Colors tab, update any of the colors that you need to change using the collected values from Step 9

- Note: The color fields support hex code, rgb(), hsl(), and any other CSS based color formats

13. Close the Service Portal Configuration tab

14. Make sure you are looking at the ServiceNow instance main UI

15. Using the Filter Navigator, find and open Service Portal > Portals

16. Click on the record titled Service Portal to open the record in the Form View

17. Review the fields on the Service Portal record and their values

18. Using the Filter Navigator, find and open Service Portal > Service Portal Home

19. A new browser tab should open and display your currently configured Service Portal

Reflect
Depending on the website you chose to imitate, you may be feeling that same twist in your gut that I am when viewing your current portal.  Don't worry.  In most cases, the basic branding leaves the site and overall theme feeling incomplete.  In the next couple scenarios we will review the other techniques for styling a Service Portal which will give you the skills to finish the styling.

Did you notice the logo on the Service Portal record that you reviewed on Step 17?

You may also have noticed some familiar values in the CSS Variables field.  It is important to realize that when you save configuration or data in ServiceNow, it is generally stored in a table, on a record somewhere in the instance.  In the Branding Editor, most of the data is stored on the Service Portal record.  The colors for example are stored as variables in the CSS Variables field.

You will also note that each Service Portal has a unique URL suffix configured on the record. The default portal uses the suffix sp which means the URL to reach the portal is dev8675309.service-now.com/sp (Replace the dev part with your instance URL).

Did you notice the use of SASS / SCSS Variables on the Service Portal record?

The Service Portal uses SASS / SCSS in a few different places. Using this pre-processor markup can simplify your CSS and make it easier to maintain.  Or you can choose to ignore it and just use plain 'ol CSS.

Did you notice the "Bootstrap Heading" on the Branding Editor preview?

The basic layout for Service Portal is driven by the Bootstrap framework.  The branding editor is actually controlling a number of SASS variables that help build the compiled Bootstrap file that is used by the portal.  If you are already familiar with Bootstrap layouts and components, then you will likely feel more comfortable as we continue through this course.

How comfortable did you feel working with the Web Inspector in Step 9?

When working with Service Portal, you will spend a lot of time working with the Web Inspector and the Javascript Console.  Whether troubleshooting your own markup or investigating and imitating styles in other sites, the Web Inspector is my go to tool when doing front-end web work.  Each browser is a little different in how the Web Inspector is accessed and displayed.  Safari for example requires enabling a special developer mode.  If you are not already comfortable with your preferred browser's Web Inspector, I recommend spending some time with it.  We will not use it extensively in this course but its difficult to stray far into Service Portal without needing it.  

Comprehend
Branding Editor

The first step in configuring a new Service Portal is setting up the basic branding and styles through the Branding Editor.  While hardly a one stop shopping for the branding configuration, it sets a solid foundation from which we can expand as we continue forward with the next steps.

Service Portal Records

As we move forward, you will be introduced to a number of different Tables / Record Types that are related to Service Portal.  It is very useful to remember that almost everything in Service Now is stored as a record on a table.  When you come across a table that you have not seen before, take some time to familiarize yourself with the fields and value types that are used.

Explore
1. What do you think would happen if you used a small background image (less than 500px wide) or a large logo image?  Try it and find out.

2. What do you think would happen if you changed the CSS color values directly on the Service Portal's CSS Variables field and updated the record?  Give it a shot and open the Branding Editor to see what happens.