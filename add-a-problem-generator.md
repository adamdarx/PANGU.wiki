**English** | [中文](zh-add-a-problem-generator)

# Add a problem generator

Add initialization to the appropriate `src/pgen/*_problems.cc` path, declare accepted input parameters, and register the `problem_id` in `src/app/problem_registry.cc`. Reuse existing packages and task contributions; a problem generator owns initial and problem-specific boundary data, not a new evolution algorithm. Add a canonical input and a focused regression or diagnostic test, then verify serial, MPI, restart, and relevant backend behavior.
