[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Tutorials|Tutorials]]

## Tutorial Nite Controller

In this tutorial the general usage of the `nite_controller` of the Movement Analysis Engine is described. Skeleton data is received from a sensor and passed to a movement controller. In this tutorial the generated Labanotation score is written to a file (XML) and additionally, the score in translated to the Scalable Vector Graphics format.

First, we need to create the nite controller to receive the skeleton data from the sensors.

	//create the nite controller which is used to get the skeleton data from the sensor
	mae::nite::nite_controller nitecontroller = mae::nite::nite_controller("SampleConfig.xml");

The movement controller used for the processing was not created, yet. We create it now using the default values for buffer size, framerate and other options. The fl_movement_controller derives from the movement controller and features laban_sequence and the general_skeleton.

	//create a movement controller to handle the skeleton data
	mae::fl::fl_movement_controller mcontroller = mae::fl::fl_movement_controller();

In the next step, we loop until a key is pressed in order to receive the skeleton data and hand it to the movement controller. The timestamp for the next frame is only used to be handed to the listeners and thus, can be set according to your needs. Here, we use zero. The nite controller returns a skeleton entry for each user. These entries can be null pointers, thus we have to check for `nullptr` and an empty vector before we can safely hand the data to the movement controller. The fact that missing frames are just omitted and therefore, the movement controller is not informed and will attach the received frames right after each other is ignored here.

	//loop until a key is pressed
	while (!nitecontroller.was_keyboard_hit())
	{
		//get the skeleton data from the stream. We get a skeleton for each user.
		std::vector<std::shared_ptr<mae::general_skeleton> > skeleton_data = nitecontroller.wait_for_update();

		//check whether the first user is listed in the vector and use it
		if (skeleton_data.size() > 0 && skeleton_data.at(0) != nullptr)
		{
			//hand the skeleton data for the first user to the movement controller
			mcontroller.next_frame(0, skeleton_data.at(0));
		}
	}

Now, the movement controller has processed all frames and a `laban_sequence` for the whole sequence was generated.

	//get the generated laban sequence
	std::shared_ptr<mae::fl::laban::laban_sequence> sequence = mcontroller.get_current_sequence();

The last step is to print the XML and SVG file.

	//print the sequence in the xml format
	sequence->xml_file("file-tutorial-nite.laban");

	//print the sequence in the svg format (landscape format, 1920x1080)
	sequence->svg_file("file-tutorial-nite.svg", 1080, 1920);




See the source code [[here|https://github.com/furylynx/MAE/blob/master/samples/tutorial-nite/src/tutorial-nite.cpp]].

[[Back to the tutorials page|Tutorials]] | [[Next (Listeners)|Tutorial-Listeners]]