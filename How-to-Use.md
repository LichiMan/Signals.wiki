# Signals
Created by ChevyRay on October 3rd, 2013 at UnityPatterns

# Features
* Create event signals that can be assigned in the editor
* Handy drop menu to select callback function on target object
* Callback functions can be restricted by parameter type
* Optionally customize callback names displayed in drop menu

# How to Use
### Button/Door Signal
Let’s say you have two objects, **Door** and **Button**. When an object touches the button, you want the button to send a signal the door to do something.

First, we’ll create the Button script. We create a signal for when the button is pressed, and when something touches the button, we Invoke() the signal.

    using UnityEngine;
    using System.Collections;
     
    public class Button : MonoBehaviour
    {
        public Signal onPress;
     
        void OnTriggerEnter(Collider other)
        {
            onPress.Invoke();
        }
    }
Then, we’ll create the Door script. This will have two functions, one that Opens the door, and another that Closes the door. We mark these functions with the [Signal] attribute so they can be called by signals.

    using UnityEngine;
    using System.Collections;
     
    public class Door : MonoBehaviour
    {
        [Signal]
        void Open()
        {
            Debug.Log("Opening door...");
        }
     
        [Signal]
        void Close()
        {
            Debug.Log("Closing door...");
        }
    }
Once these two objects are in the scene, select the Button object to see its signal in the editor. Drag your Door object into the “Target” slot, and a drop menu will appear. This allows the user to chose which function on Door should be called when the button is pressed.

![](https://lh3.googleusercontent.com/lC45tmP4sKkLN5dQ5IyXculBJV1AlvEk1a5XbJA20kAlzoFr49hKljrdOl2kDrHBYA3RztgLmHpRFMw=w1896-h921)
Simple as that!

### Sending Information
You might want to send some information to the receiving function as well. For example, let’s say you wanted to inform the door *which* button opened it by passing it a reference.

To do this, your Signal functions in Door would have a single parameter instead.

    using UnityEngine;
    using System.Collections;
     
    public class Door : MonoBehaviour
    {
        [Signal]
        void Open(Button button)
        {
            Debug.Log("Opening door...");
        }
     
        [Signal]
        void Close(Button button)
        {
            Debug.Log("Closing door...");
        }
    }
And when you create your button press signal, you’d tell it to only take functions with a single parameter of type Button, and then you can actually pass the button itself into the Invoke().

    using UnityEngine;
    using System.Collections;
     
    public class Button : MonoBehaviour
    {
        public Signal onPress = new Signal(typeof(Button));
     
        void OnTriggerEnter(Collider other)
        {
            onPress.Invoke(this);
        }
    }
This is also a handy way to restrict signals (for example, if you wanted only Button objects to be able to open doors, this would ensure that as long as only Button had the correct signal type).