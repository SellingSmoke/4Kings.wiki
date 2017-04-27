```java
package main;

import java.io.IOException;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveAction;

/**
 *
 * @author michel
 */
public class MatrixProcessForkJoin extends MatrixProcess{

    public MatrixProcessForkJoin(String fileName, String outputFileName, int[][] filter) {
        super(fileName,outputFileName,filter);
    }

    @Override
    public void process() throws IOException {
        start();
        ForkJoinPool pool = new ForkJoinPool();
        pool.invoke(new FJTask(0, 0 , oldMatrix.width(), oldMatrix.height()));
        pool.shutdown();
        stop();
        
        // WRITE NEW FILE
        newMatrix.save(outputFileName); 
    }
    
    public class FJTask extends RecursiveAction{
    
        private static final int LIMIT = 10;
        private final int originW;
        private final int originH;
        private final int width;
        private final int height;

        public FJTask(int originW, int originH, int width, int height){
            this.originW = originW;
            this.originH = originH;
            this.width = width;
            this.height = height;
        }

        @Override
        protected void compute() {

            if(width < LIMIT){
                for(int l = originW; l < width+originW; l++){
                    for(int c = originH; c < height+originH; c++){
                        int value = oldMatrix.applicateFilter(l, c, filter, fit);
                        newMatrix.addValue(l, c, value);
                    }
                }
            }else{
                
                int newWidth = width / 2;
                int newHeight = height/ 2;
                
                FJTask q1 = new FJTask(         originW,           originH, newWidth, newHeight);
                FJTask q2 = new FJTask(originW+newWidth,           originH, newWidth, newHeight);
                FJTask q3 = new FJTask(         originW, originH+newHeight, newWidth, newHeight);
                FJTask q4 = new FJTask(originW+newWidth, originH+newHeight, newWidth, newHeight);

                q1.fork();
                q2.fork();
                q3.fork();
                q4.compute();
                
                q1.join();
                q2.join();
                q3.join();
            }
        }

    }    
}
```