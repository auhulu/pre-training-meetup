ARG BASE_IMAGE=pytorch/pytorch:2.4.0-cuda12.1-cudnn9-runtime
FROM ${BASE_IMAGE}

# Workdir inside container
WORKDIR /workspace

RUN python -m pip install --upgrade pip
COPY docker/requirements.txt /tmp/requirements.txt
RUN pip install -r /tmp/requirements.txt && rm -f /tmp/requirements.txt

# Keep shell-friendly defaults
SHELL ["/bin/bash", "-lc"]
CMD ["/bin/bash"]
