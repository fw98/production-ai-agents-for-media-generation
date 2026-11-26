# Export the following environment variables

export WORKER_IMAGE=docker.io/mnrozhkov/santa-worker:v0.1.0
export BUCKET=<your-bucket>
export BUCKET_ID=<your-bucket-id>
export RUN_ID=job-homework

### Copy the .csv file with the prompts to the storage bucket

aws s3 cp assets/homework.csv s3://$BUCKET/inputs/homework.csv \
  --endpoint-url https://storage.eu-north1.nebius.cloud --profile nebius

### Create a job (do a dry run first)

nebius ai job create --dry-run --name "$RUN_ID" --image "$WORKER_IMAGE" \
  --platform gpu-h100-sxm --preset 1gpu-16vcpu-200gb \
  --disk-size 500Gi \
  --preemptible --follows-spot-price \
  --timeout 2h --restart-policy never \
  --volume "$BUCKET_ID:/data:rw" \
  --container-command bash --args "-c 'python /app/batch_inference.py --kids /data/inputs/homework.csv --n 10 --out /data/runs/batch_inference/$RUN_ID --region eu-north1 --platform gpu-h100-sxm --preset 1gpu-16vcpu-200gb --billing preemptible'"

### Get the startup time and follow the job

nebius ai job get <job_ID> --format json (started_at - created_at) 
Ex. ("2026-11-22T16:37:07.422746191Z" - "2026-11-22T16:34:50.422702Z")

nebius ai job logs <job_ID> --follow

### See the results in the bucket 

aws s3 ls --recursive s3://$BUCKET/runs/batch_inference/$RUN_ID/ \
  --endpoint-url https://storage.eu-north1.nebius.cloud --profile nebius

### Copy the images and metrics

aws s3 cp --recursive \
  s3://batch/runs/batch_inference/$RUN_ID \
  runs/batch_inference/$RUN_ID \
  --exclude "*" --include "metrics_batch.json" --include "*/illustration.png" \
  --endpoint-url https://storage.eu-north1.nebius.cloud --profile nebius

### Clean up storage 

aws s3 rm --recursive s3://$BUCKET/runs/batch_inference/$RUN_ID \
  --endpoint-url https://storage.eu-north1.nebius.cloud --profile nebius

### Check nothing is running

nebius ai job list
nebius ai endpoint list
nebius ai devlab list


### Estimate cost per asset (image only)

(startup_s + load_s) * (H100 spot price/3600)/N + median(latency_s) * (H100 spot price/3600)

N=1000: (137s + 52.6s) * (1.55/3600)/1000 + 0.8s * (1.55/3600)

