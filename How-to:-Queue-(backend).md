This page will try to explain and summarize how to work with the queue hardware object.

**NOTE**: I will (hopefully) keep this updated in parallel with the development, I know there are a few things missing, as for example how to populate tasks with real data.

**Queue and QueueModel**

The QueueModel  is a key component in MxCuBE. It handles the data model for the Queue </HardwareObjects/Queue. Each task in the queue, is a subclass of </HardwareObjects/queue_entry>, and is associated with a model data node (TaskNode).

The QueueModel and is designed to be part of a MVC like pattern, where the QueueModel acts as the **Controller**. The QueueModel has a reference to one or more RootNode objects which contain the model.

The TreeBrick (in mxcube-Qt) and the Queue hardware objects behaves as **views** for the QueueModel. The TreeBrick is displaying the tasks for the user while the Queue represents the executable ‘entity'.

The Queue contains QueueEntry objects, which each holds a reference to a TaskNode in the model. A mapping between TaskNodes and QueueEntries can be found at the end of the file HardwareObjecs/queue_entry.py. This makes it easy to add a new type of task.

**Example by code**

First of all we instantiate the queue.
```
from HardwareRepository import HardwareRepository as hwr
import sys
sys.path.append('./HardwareObjects')
import queue_model_objects_v1 as qmo
import queue_entry as qe

hwr_dir = '../../HardwareObjectsMockup.xml'
hwr = hwr.HardwareRepository(hwr_dir)
hwr.connect()

qm = hwr.getHardwareObject('queue-model')
```

If we want to add a new sample:
```
aSampleNode = qmo.Sample()
aSampleEntry = qe.SampleQueueEntry()
```
but we need to associate the model to the entry, the model is the object which holds real data (e.g. configuration parameters for a data collection)
```
aSampleEntry.set_data_model(aSampleNode)
```
and still need to add the sample (model and entry) to the queue
```
qm.add_child(qm._selected_model, aSampleNode)
#root = qm._selected_model
#root.get_children()
qm.queue_hwobj.enqueue(aSampleEntry)
#qm.queue_hwobj._queue_entry_list
#OUT: [<queue_entry.SampleQueueEntry at 0x3b9be10>]
```
But, we still need to add useful tasks to the sample. First create:
```
dcNode = qmo.DataCollection()
dcEntry = qe.DataCollectionQueueEntry()
dcEntry.set_data_model(dcNode)

centNode =  qmo.SampleCentring()
centEntry = qe.SampleCentringQueueEntry()
centEntry.set_data_model(centNode)
```

And then, add to the queue:
```
qm.add_child_at_id(1, centNode)
qm.queue_hwobj._queue_entry_list[0].enqueue(centEntry)
qm.add_child_at_id(1, dcNode)
qm.queue_hwobj._queue_entry_list[0].enqueue(dcEntry)
```

So, at this moment the _queue model_ and the_ executable queue_ (where is the glossary arrghh...) contains the same structure of elements. Now, it is time of executing that sample:
```
qm.queue_hwobj._queue_entry_list[0].execute()
2015-12-09 11:01:28,121 INFO Calling execute on: <SampleQueueEntry object at 0x3b9be10> [<SampleCentringQueueEntry object at 0x3bf96d0> []<DataCollectionQueueEntry object at 0x3bf9150> []]
INFO:queue_exec:Calling execute on: <SampleQueueEntry object at 0x3b9be10> [<SampleCentringQueueEntry object at 0x3bf96d0> []<DataCollectionQueueEntry object at 0x3bf9150> []]
```
Of course, it will fail because there are several things that need to be configured in the model (mounting mode, dc parameters, etc).
