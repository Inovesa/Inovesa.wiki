_Inovesa_ can be run either in parallel or in sequential mode. For the parallel mode, OpenCL is used. To allow for better performance, it works with relaxed memory consistence: Different copies sitting at different devices that are representing the same data can diverge. This leaves space for some pitfalls, so a disciplined data handling is advised. Thus, the _Inovesa_ uses the following design principles.

*   It can be assumed that _Inovesa_ is run either in parallel (OpenCL) or in sequential (pure C++) mode.
    There will be no switching between the modes during runtime.
    In sequential mode, there is only one copy of the data. Still, some of the following guidelines apply.
*   Newly allocated memory should be initialised (see RAII) consistently.
*   Functions that compute something shall have a both, a parallel and a sequential code path.
    They do neither need nor guarantee memory consistency.
    The parallel implementation should be non-blocking
    but add a fence so that following computational steps have the guarantee that all previous steps are finished.
*   Parallel and sequential code should yield the same results (within the limits of numerical accuracy).
*   Getter functions of classes return values based on the variables of the sequential code path.
    They do not sync memory or check for memory consistency.
*   Setter functions of classes set values at the variables of the sequential code path and sync the memory.
*   Every class implementing a parallel code path has a sync function that allows to restore memory consistency
    for all memory allocated by the object.
    (This does not imply all the data represented in the memory is consistent.
    For example, sync does not automatically update the wake field according to the bunch profile.)
