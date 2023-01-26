1/12/2023
   Attendees: Todd A. Anderson, Giorgis Georgakoudis, Stuart Archibald

   1) Todd is working on adding support for "target teams distribute parallel for" and "target teams distribute parallel for simd".  Some initial version of that should be working in the next couple days.
   2) To represent those in the LLVM IR directives, we can 1) make the main directive as DIR.OMP.TARGET but then have QUAL.OMP.TEAMS, QUAL.OMP.DISTRIBUTE, QUAL.OMP.PARALLEL.LOOP, QUAL.OMP.SIMD or 2) create a new directive DIR.OMP.TARGET.TEAMS.DISTRIBUTE.PARALLEL.LOOP.SIMD.  Giorgis is fine with either for now and #2 seems to match the structure of the code better at the moment so that is what we are going forward with.
   3) Todd is extracting the loop processing code that does the bottom increment and handles last private so that we can use the same code for "for", "parallel for" and all target variants that include "parallel for".
   4) We decided that for now Giorgis would try to do the code manipulation to add the outer chunking loop necessary to implement "distribute".
   5) Todd mentioned that he would try to get the Intel product team that would eventually maintain this in open source to engage early and as a first step add their Numba spirv backend and compile the outlined target functions using that backend to allow us to target multiple accelerator architectures.
   6) Stuart mentioned Tardis supernova and stumpy as two projects that might be interested in engaging with our target work early.

1/26/2023
   Attendees: Todd A. Anderson, Giorgis Georgakoudis, Stuart Archibald

   1) PyOMP will only support Python 3.8+ going forward from this point.
   2) Giorgis found problem with parallel for "extra code" detection in python 3.8.  Todd will fix that and assume that only Python 3.8 needs to work.
   3) Giorgis found some issue with some numba functions like numba_gil_ensure not available in target code so he linked in numba's helperlib for the cpu target to get around that issue.
   4) Giorgis found some issues with separate parallel for inside target region and will send those code examples to Todd.
   5) There are issues with omp functions like omp_get_thread_num inside non-cpu target regions.  We need an overload or the older separate typing and lowering methods for the cuda target for those functions as mentioned by Stuart with some code examples below.

[9:53 AM] stuart (Guest)
function = types.ExternalFunction('omp_get_num_threads', types.intp())

[9:55 AM] stuart (Guest)
@overload(omp_get_num_threads)def ol():   def impl():      return function()    return impl
