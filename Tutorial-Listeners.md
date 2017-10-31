[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Tutorials|Tutorials]]

## Listeners

In this tutorial the usage of listeners within the Movement Analysis Engine is described. A bvh file is read and passed to a movement controller. The movement controller is the basic controller used for the processing of skeleton data in order to create Labanotation scores and do the gesture recognition based on them. A listener is registered to receive recognition events for the movement stored in the bvh file.

### Listener Class

First, we need to create a listener to handle events provided by the movement controller. Here, we are listening to recognition events, but other listeners work similarly. The listener needs to derive from the `i_recognition_listener`, thus we create our recognition listener:

	class recognition_listener : public mae::i_recognition_listener<mae::fl::laban::laban_sequence>

In the definition of the method `on_recognition` we simply print the titles of all recognized sequences.

	//simply print the gesture's title for each recognized sequence
	for (std::shared_ptr<mae::fl::laban::laban_sequence> sequence : sequences)
	{
		std::cout << "A sequence was recognized: '" << sequence->get_title() << "' at " << timestamp << std::endl;
	}

There are two methods for receiving recognition events. Which method will be invoked depends on the setting of the movement controller. There is an option for title only events which will only send the sequence's titles. Since more than one gesture may be recognized within one frame, a vector of sequences is passed to the listener.

### Main Method

Initialization is done analogously to the [[BVH Reading Tutorial|Tutorial-BVH-Reading]]. To register the given sequence `swipe.laban`, we first create a `laban_reader`.

	//create a laban sequence reader
	mae::fl::laban::laban_sequence_reader laban_reader;

Next, we parse the `swipe.laban` file.

	//read the definition of a swipe gesture
	std::shared_ptr<mae::fl::laban::laban_sequence> swipe_sequence = laban_reader.read_sequence_file("swipe.laban");

Then, we register the read sequence to the movement controller.

	//register the gesture for recognition
	mcontroller.register_sequence(swipe_sequence);

To receive events, we create a listener...

	//create a recognition listener that listens to recognized sequences
	std::shared_ptr<recognition_listener> rec_listener = std::make_shared<recognition_listener>();

... and register it to the movement controller.

	//register the listener
	mcontroller.add_listener(rec_listener);

Finally, we iterate the skeleton data and hand it to the movement controller. In case a sequence is recognized, the movement controller invokes the `on_recognition` method of the registered listener, which simply prints the sequence title here (see above).


See the source code [[here (tutorial-listeners.cpp)|https://github.com/furylynx/MAE/blob/master/samples/tutorial-listeners/src/tutorial-listeners.cpp]], [[here (recognition_listener.hpp)|https://github.com/furylynx/MAE/blob/master/samples/tutorial-listeners/src/recognition_listener.hpp]] and [[here (recognition_listener.cpp)|https://github.com/furylynx/MAE/blob/master/samples/tutorial-listeners/src/recognition_listener.cpp]].

[[Back to the tutorials page|Tutorials]] | [[Next (Custom Skeletons)|Tutorial-Custom-Skeletons]]
