# DeclarativelessUI

Write a desktop app in avalonia mvvm. It has one purpose.

When you give it a json config file., it parese the file to find names of variables and their type. For each variable, based on type it uses an AI agent to create UI component that can act as a control to allow user to input the variable's value. So for several variabales it will create several controls and put themon the window. To create the controls it uses a web framework that you specify in the config file to wtite web code for that framework to displau thaty type of control in thast framerwork. The window is actually a webview component, afrter wirting the code to dispaly the controls  on a webpage, it writes the code and loads it in the webview.