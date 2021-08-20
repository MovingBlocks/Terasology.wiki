## Memory Usage

<dl>
<dt>--max-data-size</dt>
<dd>
     * Limit the amount of memory the operating system will allow this program.
     * <p>
     * Enforced by the operating system instead of the Java Virtual Machine, this limits memory usage
     * in a different way than setting Java's maximum heap size (the <code>-Xmx</code> java option).
     * Use this to prevent Terasology from gobbling all your system memory if it has a memory leak.
     * <p>
     * Set this limit to a number larger than the maximum java heap size. It is normal for a process to
     * need <em>some</em> additional memory outside the java heap.
     * <p>
     * This is currently only implemented on Linux.
     * <p>
     * On Windows, you may be able to set a limit using one of these external tools:
     * <ul>
     *     <li><a href="https://docs.microsoft.com/en-us/windows-hardware/drivers/devtest/application-verifier">Application Verifier
     *         (<code>AppVerif.exe</code>)</a>, available from the Windows SDK
     *     <li><a href="https://github.com/lowleveldesign/process-governor">Process Governor (<code>procgov</code>)</a>,
     *         an open source third-party tool
     *
     * @param bytes maximum allowed size
     * @see <a href="https://docs.oracle.com/en/java/javase/11/tools/java.html#GUID-3B1CE181-CD30-4178-9602-230B800D4FAE">Java command-line options</a>
     * @see <a href="https://man7.org/linux/man-pages/man2/setrlimit.2.html">setrlimit(2)</a>
does this render well?
</dd>
<dt>--oom-score</dt>
<dd>
     * Make the Linux Out-of-Memory killer more likely to pick Terasology.
     * <p>
     * When a Linux system runs out of available memory, it invokes the Out of Memory killer (aka <i>OOM killer</i>) to
     * choose a process to terminate to free up some memory.
     * <p>
     * Add to this score if you want to make Terasology a bigger target. Why? If you'd rather the game process be the
     * thing that gets killed instead of some other memory-hungry program, like your browser or IDE. A score of 1000 is
     * equivalent to saying “this process is taking <em>all</em> the memory.”
     * <p>
     * This out-of-memory score is a Linux-specific mechanism.
     *
     * @param adjustment how much worse to make the score, 0–1000
     *
     * @see <a href="https://man7.org/linux/man-pages/man5/proc.5.html#:~:text=/proc/%5Bpid%5D/-,oom_score_adj,-(since">proc(5)</a>
</dd>
</dl>