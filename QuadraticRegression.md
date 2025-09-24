## Program Specifications 
The QuadraticRegression class is a dedicated, stateless utility designed to perform quadratic regression. Its purpose is to take a set of distance and velocity data points and, from that data, calculate the coefficients for the best-fit quadratic equation. The program's core functionality is to transform empirical data into a predictive mathematical model that can be used by other parts of the robot's control software, such as an OpMode for a launcher. It is designed for reusability, testability, and clear separation of concerns, ensuring it can be used in any program that requires this specific calculation without being tied to a specific application's state or hardware. 
## Application Interface (API) 
Because this is a utility class and not a standalone application, it doesn't have a traditional graphical or command-line user interface. Instead, its "application interface" is its Application Programming Interface (API), which other software developers use to interact with it. 
The public interface consists of a single static method and a public static inner class for the return type.

1. The Coefficients Class

This is a data-holding class that provides a structured way to return the results of the calculation.

    Members:

        double a: The coefficient of the d2 term.

        double b: The coefficient of the d term.

        double c: The constant term.

    Methods:

        toString(): Returns a formatted string representation of the quadratic equation, which is useful for logging and debugging.

        equals() and hashCode(): Standard methods for comparing and hashing Coefficients objects.

2. The calculateCoefficients() Method

This is the main entry point for the utility's core functionality.

    Signature: public static Coefficients calculateCoefficients(double[] distances, double[] velocities)

    Parameters:

        double[] distances: An array of distance values.

        double[] velocities: An array of velocity values.

    Return Value: A Coefficients object containing the calculated a, b, and c values.

    Behavior:

        The method iterates through the input arrays to compute the sums required for the regression.

        It then solves a system of linear equations to find the best-fit quadratic coefficients.

        It throws an `IllegalArgumentException` if the input arrays are not of equal length or contain fewer than three data points, ensuring a stable and reliable calculation.

This design makes the utility very easy to use. A developer simply needs to provide two arrays of data, and the method will return an object with the coefficients, ready for use.

<[prev]()> <[home](https://github.com/baqwas/FtcRobotController/wiki)>