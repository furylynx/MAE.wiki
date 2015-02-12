[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Tutorials|Tutorials]]

## First Steps - BVH Reading

In this tutorial the general usage of the Movement Analysis Engine is described. A bvh file is read and passed to a movement controller. The movement controller is the basic controller used for the processing of skeleton data in order to create Labanotation scores and do the gesture recognition based on them. Listeners can be registered to receive events. The gesture recognition and the registration of listeners will be discussed later. In this tutorial the generated Labanotation score is written to a file (XML) and additionally, the score in translated to the Scalable Vector Graphics format.


First, we need to create the bvh controller to read the skeleton data from the file.

	//create a bvh controller for bvh file reading
	mae::fl::bvh_controller reader = mae::fl::bvh_controller();

Next, we can read the bvh file. For the present [[file|https://github.com/furylynx/MAE/blob/master/samples/tutorial-bvhreader/file.bvh]], the default specification can be used. For custom bvh files not in the format as created by the Movement Analysis Engine, a custom specification must be provided. This is discussed in the [[next tutorial|Tutorial-General-BVH-Reading]].

	//read the bvh file 'file.bvh' present in the current directory
	std::shared_ptr<mae::fl::bvh_data> data = reader.read_bvh_file("file.bvh", mae::fl::bvh_spec::default_spec());

Now, we can assign the skeleton data.

	//get the skeleton data from the bvh data
	std::vector<std::shared_ptr<mae::general_skeleton> > skeleton_data = data->get_skeleton_data();

The movement controller used for the processing was not created, yet. We create it now using the default values for buffer size, framerate and other options. The `fl_movement_controller` derives from the movement controller and features `laban_sequence` and the `general_skeleton`.

	//create a movement controller to handle the skeleton data
	mae::fl::fl_movement_controller mcontroller = mae::fl::fl_movement_controller();

In the next step, we iterate the skeleton data and hand it to the movement controller. The timestamp for the next frame is only used to be handed to the listeners and thus, can be set according to your needs.

	//iterate the frames of skeletons
	for (std::size_t i = 0; i < skeleton_data.size(); i++)
	{
		//hand the skeleton data to the movement controller
		mcontroller.next_frame(i, skeleton_data.at(i));
	}

Now, the movement controller has processed all frames and a `laban_sequence` for the whole sequence was generated.

	//get the produced laban sequence
	std::shared_ptr<mae::fl::laban::laban_sequence> sequence = mcontroller.get_current_sequence();

The last step is to print the XML and SVG file.

	//print the sequence in the xml format
	sequence->xml_file("file.laban");

	//print the sequence in the svg format (landscape format, 1920x1080)
	sequence->svg_file("file.svg", 1080, 1920); 




See the source code [[here|https://github.com/furylynx/MAE/blob/master/samples/tutorial-bvhreader/src/tutorial-bvhreader.cpp]].

[[Back to the tutorials page|Tutorials]] | [[Next (General BVH Reading)|GeneralBVHReading]]
