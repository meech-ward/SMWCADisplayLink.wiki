# Timer based animations

Timer based animations can be handy to use because you don’t have to calculate an entire animation before executing it. This means you can adjust animation logic whenever you like making it a great option when animations can change due to user input.


### NSTimer:
Using an NSTimer to perform timer based animations

Since the title of this is Timer based animations, you might immediately think we will be using NSTimers. Although NSTimers can be used to achieve animations, they are usually not the best option.

Every Thread, including the main thread, has an NSRunLoop object. A Run Loop handles input 
from various sources such as mouse and keyboard / touch events, network packets, and of course NSTimer events.

The Run Loop keeps all these events in a stack and handles them one at a time. That means that if a run loop handling our animation NSTimer is also handling an event that is slow to complete, then the timer could be delayed. This could make our animations appear laggy or choppy.


### CADisplayLink:
Using a CADisplayLink to perform timer based animations

A CADisplayLink is like an NSTimer but is provided by the Core Animation framework. They share a similar interface but a Display Link but is always synchronized to the refresh rate of the display and will fire immediately before the screen redraws, 60 times per second. 

You can change this by setting the Display Link’s timeInterval property. By default it is set to 1 so it fires before each frame. If you set this to 2, it will fire every other frame reducing the animation quality to 30 frames per second. Set it to 3 and your animation will be 20 frames per second.

Here is an example of a CADisplayLink that will call the step method before each frame update (60 times per second):

    - (void)startTimer {
	    CADisplayLink *timer;
	    timer = [CADisplayLink displayLinkWithTarget:self selector:@selector(step:)];
	    timer. frameInterval = 1;
            [timer addToRunLoop:[NSRunLoop mainRunLoop] forMode:NSDefaultRunLoopMode];
    }

    -(void)step:(CADisplayLink *)timer {
	    // Perform 1 frame of animation
    }

### Run Loop Modes
As you can see, we are required to add the timer to a Run Loop with a Run Loop mode. Here, we’re using the main run loop on the main thread because all UI updates have to be made on the main thread. As for the Run Loop Mode, lets first take a look at the different built-in modes:

NSDefaultRunLoopMode: The most commonly used run-loop mode, this has a default priority.
NSRunLoopCommonModes: Adding anything to this mode automatically registers it in each run loop mode, giving it a high priority, but it should be used with care.
UITrackingRunLoopMode: Used for tracking control animations such as UIScrollView.

If your animation is not running smoothly using NSDefaultRunLoopMode, you can try using NSRunLoopCommonModes but be careful because this can cause all other animations to become slow or unresponsive.

You can also add multiple run loop modes to the timer:

    [timer addToRunLoop:[NSRunLoop currentRunLoop] forMode:NSDefaultRunLoopMode];
    [timer addToRunLoop:[NSRunLoop currentRunLoop] forMode:UITrackingRunLoopMode];

This will make sure that the animation isn’t effected by the user scrolling a UIScrollView.


### Delayed Frames:

Using a CADisplay link is good, but it doesn’t solve all problems. There are still things outside of your control that can cause a frame to be skipped. If there is a delay in the run loop, an NSTimer will fire the next chance it gets, causing the frame to be delayed. If a CADisplayLink is delayed, it will skip the frame completely, and fire again on the next screen update.

To handle this we can calculate the time in-between frame updates and use that to keep track of the amount of time that the animation has been running. We can then use that to determine a percentage of how far through the animation we are, then update the view to reflect that part of the animation.

    - (void)startTimer {
        // Start the timer
        self.lastStep = CACurrentMediaTime();
        self.currentDuration = 0;
        self.timer = [CADisplayLink displayLinkWithTarget:self selector:@selector(step:)];
        [self.timer addToRunLoop:[NSRunLoop mainRunLoop] forMode:NSDefaultRunLoopMode];
    }

    - (void)step:(CADisplayLink *)timer {
        // Calculate the time since the last step
        CFTimeInterval thisStep = CACurrentMediaTime();
        CFTimeInterval stepDuration = thisStep - _lastStep;
        self.lastStep = thisStep;
    
        // Update the time offset
        self.currentDuration = MIN(_currentDuration + stepDuration, _duration);
    
        // Get the percentage of animation completion
        CGFloat percent = (_currentDuration / _duration)*100.0;
    
        // Perform animation updates
  
    
        // Stop the timer if we've reached the end
        if (_currentDuration >= _duration) {
            [self stopTimer];
        }
    }

Go to [https://github.com/meech-ward/SMWCADisplayLink](https://github.com/meech-ward/SMWCADisplayLink) for a working example.